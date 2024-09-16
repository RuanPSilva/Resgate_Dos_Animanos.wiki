# Menu

O menu contém 4 telas: tela inicial, tela de fases, tela de tutorial e tela de história.

## Tela Inicial
Temos o nome do jogo, os botões de Iniciar Jogo, Fases, Tutorial e História. Onde quando clica no botão ativa a tela clicada e desativa a inicial. Também tem o botão sair para fechar a aplicação. <br>
![image](https://github.com/user-attachments/assets/b5cd977f-f949-430a-b01c-d8162a934ccf) <br>

## Tela Fases
Tem as 5 fases onde você pode escolher onde jogar. <br>
-- imagem <br>

## Tela Tutorial
Explica como jogar e os controles do jogo. <br>
![image](https://github.com/user-attachments/assets/c804642a-cb7d-426a-a685-3b675f1b7d77) <br>

## Tela História
Contêm a história completa do jogo.<br>
![image](https://github.com/user-attachments/assets/b32539eb-8849-448a-b838-36db38e15b8e) <br>

# No Jogo
## Menu Pause
Ao clicar a tecla ESC pausa o jogo e abre um painel para você voltar ao menu ou voltar para o jogo. <br>
![image](https://github.com/user-attachments/assets/fa29f306-6344-49ef-8c7c-d00aaa4f17df) <br>

## Animal mais próximo
No canto superior direito indica qual animal está mais próximo de você, mostrando a quantos metros está dele. Isso foi feito utilizando um código que pega o objeto com tag "animal" mais próximo, calcula a distânica e atualiza o texto. <br>

``` C#
using UnityEngine;
using TMPro; // Certifique-se de importar o namespace para o TextMeshPro

public class DistanciaAnimal : MonoBehaviour
{
    public TextMeshProUGUI distanceText; // Referência ao componente TextMeshPro para mostrar a distância
    private Transform player; // Referência ao jogador

    void Start()
    {
        player = GetComponent<Transform>();
    }
    void Update()
    {
        // Encontra o animal mais próximo
        GameObject closestAnimal = FindClosestAnimal();

        if (closestAnimal != null)
        {
            // Calcula a distância entre o jogador e o animal mais próximo
            float distance = Vector3.Distance(player.position, closestAnimal.transform.position);

            // Exibe a distância no TextMeshPro
            distanceText.text = "Animal: " + Mathf.Round(distance) + " metros";
        }
        else
        {
            distanceText.text = "Nenhum animal encontrado.";
        }
    }

    // Função para encontrar o objeto com a tag "animal" mais próximo do jogador
    GameObject FindClosestAnimal()
    {
        GameObject[] animals = GameObject.FindGameObjectsWithTag("animal"); // Acha todos os objetos com a tag "animal"
        GameObject closest = null;
        float minDistance = Mathf.Infinity;

        foreach (GameObject animal in animals)
        {
            float distance = Vector3.Distance(player.position, animal.transform.position);

            if (distance < minDistance)
            {
                closest = animal;
                minDistance = distance;
            }
        }

        return closest;
    }
}
``` 
<br>


![image](https://github.com/user-attachments/assets/86fca33a-a7e2-482f-9bd4-e6438edf5206)





