# Movimento

## Variáveis
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/64446b76-38f4-4dd1-83b1-ee775138ddf3)<br>
Nas variáveis temos a velocidade do  movimento do pulo e e de corrida, a energia máxima, um 'booleano' para saber se está correndo e um 'gameobject' para vincular o 'Slider' da energia.<br>

## Andar, pular e correr
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/16c3629c-1867-47d1-9b90-55a5113baf07)
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/b7cfc093-02d5-418f-b526-7b8755f261b2)
![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/4e8f4074-14cc-4e89-a5c1-1f53af920bfa)
<br>

Um código simples para se movimentar com WASD e pular com o espaço. A função correr é ativada quando o jogador segura a tecla R e a energia é maior que 0. Portanto, se a tecla R está sendo pressionada, ativa-se o booleano 'estaCorrendo' e o método correr. O booleano faz com que a velocidade mude, somando a velocidade de corrida, e o método correr consome 1 ponto de energia enquanto o jogador está correndo e atualiza o valor do slider, que foi vinculado aos atributos 'maxValue' e 'value' no método start. O método recuperarEnergia verifica se o jogador não está correndo e se a energia é menor que o valor máximo. Caso verdadeiro, ele repete a cada 1 segundo (configurado com 'InvokeRepeating' no método 'start'), soma 50 à energia e atualiza o valor do slider.<br>

# FuncoesBotao

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/27b8c113-4561-4716-9465-c209f728e45c)<br>
Esse script armazena as funções dos botões:
* QuitGame: Fechar o jogo;
* PlayGame: Inicia o jogo;
* RestartScene: Reinicia a fase;
* VoltarMenu: Volta ao menu inicial.<br>
# JumpScare
## Variáveis

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/20a5074d-737e-4970-a783-4f1c0bc80d0f)<br>
Temos 'gameobjects' para ativar e desativar objetos. <br>

## Perder e Jumpscare

![image](https://github.com/RuanPSilva/EnredoSp/assets/127630556/5313ad20-33a3-4a12-9d39-a127db6d5089)



