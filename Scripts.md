# Movimento



``` C#

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class Movimento : MonoBehaviour
{
    CharacterController controller;
    private AudioSource som;

    Vector3 forward;
    Vector3 strafe;
    Vector3 vertical;
    Vector3 finalVelocity;

    float forwardSpeed = 6f;
    float strafeSpeed = 6f;
    public float veloCorrida = 12f; // Velocidade de corrida
    public float veloAndando = 6f; // Velocidade de caminhada

    float gravity;
    public float jumpSpeed;
    public float maxJumpHeight = 2f;
    float timeToMaxHeight = 0.5f;

    public float energia = 100f; // A energia inicial do guarda
    public Slider sliderEnergia; // O slider que mostra a energia do guarda
    private bool estaCorrendo = false;

    public RaycastFinal raycastFinal;
    private bool completou = false;
    public GameObject txtVaParaOFinal;

    public GameObject pauseMenuUI; // Referência ao GameObject do menu de pausa
    private bool isPaused = false; // Estado do jogo (pausado ou não)

    void Start()
    {
        controller = GetComponent<CharacterController>();

        gravity = (-2 * maxJumpHeight) / (timeToMaxHeight * timeToMaxHeight);
        jumpSpeed = (2 * maxJumpHeight) / timeToMaxHeight;

        sliderEnergia.maxValue = energia;
        sliderEnergia.value = energia;
        // Começa a regenerar energia após 5 segundos
        InvokeRepeating("RegenerarEnergia", 1f, 1f);

        GameObject somClick = GameObject.FindWithTag("somclick");
        som = somClick.GetComponent<AudioSource>();
    }

    void Update()
    {
        Mover();
        Pular();
        Correr();

        // Verifica se a tecla ESC foi pressionada
        if (Input.GetKeyDown(KeyCode.Escape))
        {
            if (!isPaused)
            {
                Pause();
            }
        }
    }

    // Método para despausar o jogo, chamado pelo botão
    public void Resume()
    {
        som.Play();
        pauseMenuUI.SetActive(false); // Esconde a tela de pausa
        Time.timeScale = 1f; // Volta o tempo do jogo ao normal
        Cursor.lockState = CursorLockMode.Locked; // Bloqueia o cursor
        Cursor.visible = false; // Torna o cursor invisível
        isPaused = false; // Define que o jogo não está mais pausado
    }

    // Método para pausar o jogo
    void Pause()
    {
        som.Play();
        pauseMenuUI.SetActive(true); // Mostra a tela de pausa
        Time.timeScale = 0f; // Congela o tempo do jogo
        Cursor.lockState = CursorLockMode.None; // Desbloqueia o cursor
        Cursor.visible = true; // Torna o cursor visível
        isPaused = true; // Define que o jogo está pausado
    }

    public void Mover()
    {
        float forwardInput = Input.GetAxisRaw("Vertical");
        float strafeInput = Input.GetAxisRaw("Horizontal");

        forward = forwardInput * forwardSpeed * transform.forward;
        strafe = strafeInput * strafeSpeed * transform.right;

        finalVelocity = forward + strafe + vertical;

        controller.Move(finalVelocity * Time.deltaTime);
        if (txtVaParaOFinal != null)
        {
            if (raycastFinal.deletionCount == 10 && !completou)
            {
                txtVaParaOFinal.SetActive(true);
            }
            else
            {
                txtVaParaOFinal.SetActive(false);
            }
        }
    }

    public void Pular()
    {
        vertical += gravity * Time.deltaTime * Vector3.up;

        if (controller.isGrounded)
        {
            vertical = Vector3.down;
        }

        if (Input.GetKeyDown(KeyCode.Space) && controller.isGrounded)
        {
            vertical = jumpSpeed * Vector3.up;
        }

        if (vertical.y > 0 && (controller.collisionFlags & CollisionFlags.Above) != 0)
        {
            vertical = Vector3.zero;
        }
    }

    void Correr()
    {
        if (Input.GetKey(KeyCode.LeftShift) && energia > 0) // O guarda só pode correr se a energia for maior que 0
        {
            estaCorrendo = true;
            forwardSpeed = veloCorrida; // Aumenta a velocidade para correr
            energia -= 0.7f; // A energia diminui em 10 unidades quando o guarda corre
            sliderEnergia.value = energia; // Atualiza o valor do slider
        }
        else
        {
            estaCorrendo = false;
            forwardSpeed = veloAndando; // Retorna à velocidade normal
        }
    }

    void RegenerarEnergia()
    {
        if (!estaCorrendo && energia < 200) // Se o guarda não está correndo e a energia é menor que 100
        {
            energia += 50; // A energia aumenta em 10 unidades
            sliderEnergia.value = energia; // Atualiza o valor do slider
        }
    }

    private void OnTriggerEnter(Collider other)
    {
        if (other.gameObject.CompareTag("fim") && raycastFinal.deletionCount == 10)
        {
            Debug.Log("cOLIDIOU COM: " + other);
            completou = true;
            raycastFinal.VerificarVitoria();
        }
    }

    private void OnCollisionEnter(Collision other)
    {
        if (other.gameObject.CompareTag("naoacabou"))
        {
            Debug.Log("colidio com naoacabou");
            StartCoroutine(raycastFinal.AtivarTxt());
        }
    }
}

``` 
<br>

## Andar, pular e correr
Um código simples para se movimentar com WASD e pular com a barra de espaço. A função de correr é ativada quando o jogador segura a tecla shift e a energia é maior que 0. Portanto, se a tecla shift está sendo pressionada, ativa-se o booleano `estaCorrendo` e o método correr. O booleano faz com que a velocidade mude, somando a velocidade de corrida, e o método correr consome 1 ponto de energia enquanto o jogador está correndo e atualiza o valor do slider, que foi vinculado aos atributos `maxValue` e `value` no método start. O método recuperarEnergia verifica se o jogador não está correndo e se a energia é menor que o valor máximo. Caso verdadeiro, ele repete a cada 1 segundo (configurado com `InvokeRepeating` no método `start`), soma 50 à energia e atualiza o valor do slider.<br>

## Pausar
Nesse script também tem os métodos Pause e Resume, onde ao clicar a tecla ESC pausa ou retoma o jogo com a função 'Time.timeScale', ativa a tela de pause com as opções de voltar ao menus e voltar ao jogo.
# Rotação da Câmera
``` C#

using System.Collections;
using UnityEngine.SceneManagement;
using System.Collections.Generic;
using UnityEngine;
using System;

public class RotacaoCamera : MonoBehaviour
{
    public Transform corpoPlayer;
    public Transform cabecaPlayer;
    public float sensibilidadeCam = 10f;

    float rotationX = 0;
    float rotationY = 0;

    float angleYmin = -90;
    float angleYMax = 90;

    float smoothRotx = 0;
    float smoothRoty = 0;

    float smoothCoefx = 0.05f;
    float smoothCoefy = 0.05f;
    private void Start() {
        
    }
private void LateUpdate() {
    transform.position = cabecaPlayer.position;
}
    
    private void Update() {
        RotacionarCamera();
    }

    private void RotacionarCamera()
    {
        float verticalDelta = Input.GetAxisRaw("Mouse Y") * sensibilidadeCam;
        float horizontalDelta = Input.GetAxisRaw("Mouse X") * sensibilidadeCam;

        smoothRotx = Mathf.Lerp(smoothRotx, horizontalDelta, smoothCoefx);
        smoothRoty = Mathf.Lerp(smoothRoty, verticalDelta, smoothCoefy);

        rotationX += horizontalDelta;
        rotationY += verticalDelta;

        rotationY = Math.Clamp(rotationY, angleYmin, angleYMax);

          corpoPlayer.localEulerAngles = new Vector3(0, rotationX, 0);


        transform.localEulerAngles = new Vector3(-rotationY, rotationX, 0);
    }
}

```
<br>

Esse script faz a rotação de câmera pelo mouse, ele posiciona a câmera na cabeça do Player e limita até onde pode rotacionar simulando seu pescoço. A velocidade de rotação é definida em 'sensibilidadeCam'.<br>
# Funções do Botão

``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.UI;

public class FuncoesBotao : MonoBehaviour
{
     private AudioSource som;

    void Start()
    {
        GameObject somClick = GameObject.FindWithTag("somclick");
        som = somClick.GetComponent<AudioSource>();
    }

    public void Sair()
    {
        som.Play(); 
        Debug.Log("Sair");
        Application.Quit(); 
    }

    public void Fase1()
    {
        som.Play();
        SceneManager.LoadScene("Fase1Clube");
    }

    public void Fase2()
    {
        som.Play();
        SceneManager.LoadScene("Fase2Paranapiacaba");
    }

    public void Fase3()
    {
        som.Play();
        SceneManager.LoadScene("Fase3Galeria");
    }

    public void Fase4()
    {
        som.Play();
        SceneManager.LoadScene("Fase4Liberdade");
    }

    public void Fase5()
    {
        som.Play();
        SceneManager.LoadScene("Fase5Final");
    }

    public void VoltarMenu()
    {
        som.Play();
        Time.timeScale = 1f;
        SceneManager.LoadScene("MenuInicial");
    }
}

using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class FuncoesBotaoMenu : MonoBehaviour
{
    public GameObject telaInicial;
    public GameObject telaFases;
    public GameObject telaHistoria;
    public GameObject telaTutorial;
     private AudioSource som;

    void Start()
    {
        GameObject somClick = GameObject.FindWithTag("somclick");
        som = somClick.GetComponent<AudioSource>();
    }

    // Método para voltar para a tela inicial
    public void VoltarTelaInicial()
    {
        som.Play();
        telaInicial.SetActive(true);
        telaFases.SetActive(false);
        telaHistoria.SetActive(false);
        telaTutorial.SetActive(false);
    }

    // Método para ativar a tela de fases
    public void MostrarTelaFases()
    {
        som.Play();
        telaInicial.SetActive(false);
        telaFases.SetActive(true);
        telaHistoria.SetActive(false);
        telaTutorial.SetActive(false);
    }

    // Método para ativar a tela de história
    public void MostrarTelaHistoria()
    {
        som.Play();
        telaInicial.SetActive(false);
        telaFases.SetActive(false);
        telaHistoria.SetActive(true);
        telaTutorial.SetActive(false);
    }

    // Método para ativar a tela de tutorial
    public void MostrarTelaTutorial()
    {
        som.Play();
        telaInicial.SetActive(false);
        telaFases.SetActive(false);
        telaHistoria.SetActive(false);
        telaTutorial.SetActive(true);
    }

    
}


``` 

<br>
Esses scripts armazenam as funções dos botões:<br>
Mudar as fases;<br>
Abrir janelas no menu;<br>
Sair do jogo;<br>
Voltar para o menu.<br>

# JumpScare
``` C#

using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.SceneManagement;
using UnityEngine.EventSystems;
using UnityEngine.Playables;


public class JumpScare : MonoBehaviour
{
    public GameObject telaperdeu; // Objeto para ativar
    public GameObject telajogo;
    public PlayableDirector cutscene;
    public GameObject cutsceneOBJ;

private void OnTriggerEnter(Collider other) 
{
      if (other.gameObject.tag == "guarda")
        {
            Debug.Log("colidiu com guarda");
           PerdeuJumpScare();
        }
    
}
      
    public void AtivarTelaPerdeu()
    {
        telaperdeu.SetActive(true);
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
    }

  

    public void PerdeuJumpScare()
    {
            
            telajogo.SetActive(false);
            cutscene.Play();
            cutsceneOBJ.SetActive(true);
        
            Invoke("AtivarTelaPerdeu", (float)cutscene.duration);
    }

}

``` 

## Perder e Jumpscare

Quando o lobisomem colide com o jogador, ativa a tela de "perdeu" junto com o JumpScare, que é um susto feito com TimeLine. Após o tempo da cutscene ativa a tela perdeu.<br>

# LobisomenCaça

``` C#

using UnityEngine;
using UnityEngine.AI;

public class LobisomenCaca: MonoBehaviour
{
    public Transform alvo; // o alvo que o lobisomem deve seguir
    private NavMeshAgent agente; // o NavMeshAgent anexado a este objeto
    private Animator animator; 


    void Start()
    {
        // Obtém o NavMeshAgent anexado a este objeto
        agente = GetComponent<NavMeshAgent>();
        animator = GetComponent<Animator>();
    }

    void Update()
    {
       
        Seguiranimar();
    }

    private void Seguiranimar()
    {
         // Define o destino do agente para a posição do alvo
        agente.SetDestination(alvo.position);

        //Animações de andar e parar

        if (agente.velocity != Vector3.zero)
        {
            animator.SetBool("andando", true);
        }
        else
        {
            animator.SetBool("andando", false);
        }
    }

}
``` 

## Perseguição 
Primeiro, pega o componente `NavMeshAgent` que serve para o lobisomem seguir o guarda e define o alvo dele (guarda). Para ele poder andar sozinho no mapa, foi criado um NavMeshSurface que define onde ele pode andar. Para animar verifica de a velocidade dele é diferente de 0 para ativar o bool andando.<br>

# RayCast

``` C#
using System.Collections;
using System.Collections.Generic;
using TMPro;
using UnityEngine;
using UnityEngine.SceneManagement;

public class Raycast : MonoBehaviour
{
    public Camera cam;
    public string targetLayer = "TransparentFX";
    public float maxDistance = 100f; // Defina a distância máxima aqui
    public GameObject txtcliquepararegastar; // O objeto que será ativado
    public TextMeshProUGUI txtanimaisresgatados; // Referência ao TextMeshPro

    private int deletionCount = 0; // Variável para contar as deleções

    public GameObject telaFinal;
    public GameObject telaJogo;
    public GameObject lobisomen;

    void Start()
    {
        Cursor.lockState = CursorLockMode.Locked;
        Cursor.visible = false;
    }

    void Update()
    {
        ResgatarAnimais();
        VerificarVitoria();
    }

    public void ResgatarAnimais()
    {
        // Cria um raycast na direção do cursor
        Ray ray = cam.ScreenPointToRay(Input.mousePosition);
        RaycastHit hit;

        // Verifica se o raycast atingiu um objeto dentro da distância máxima
        if (Physics.Raycast(ray, out hit, maxDistance))
        {
            // Verifica se o objeto está na layer "TransparentFX"
            if (hit.transform.gameObject.layer == LayerMask.NameToLayer(targetLayer))
            {
                // Ativa o objeto
                txtcliquepararegastar.SetActive(true);

                // Verifica se o botão esquerdo do mouse foi clicado
                if (Input.GetMouseButtonDown(0))
                {
                    // Deleta o objeto
                    Destroy(hit.transform.gameObject);
                    deletionCount++;
                    txtanimaisresgatados.text = "Animais resgatados: " + deletionCount + "/5";
                }
            }
            else
            {
                // Desativa o objeto se o raycast não está mais detectando um objeto na layer "TransparentFX"
                txtcliquepararegastar.SetActive(false);
            }
        }
        else
        {
            // Desativa o objeto se o raycast não está mais detectando um objeto
            txtcliquepararegastar.SetActive(false);
        }
    }

    public void VerificarVitoria()
    {
        if (deletionCount == 5)
        {
            // Ativa o objeto telaFinal

            telaFinal.SetActive(true);
            telaJogo.SetActive(false);
            lobisomen.SetActive(false);
            Cursor.lockState = CursorLockMode.None;
            Cursor.visible = true;
        }
    }
}

``` 
## Ganhar e resgatar animais

Este código serve para resgatar os animais e ganhar o jogo. Começa bloqueando o cursor no meio da tela e o tornando invisível. No Update, cria um RayCast na direção do cursor. Verifica se está na distância máxima e na layer "TransparentFX". Caso verdadeiro, ativa o texto "Clique para resgatar"; caso contrário, desativa. Se o botão esquerdo do mouse for clicado, ele destrói o animal, adiciona um na contagem de animais pegos e atualiza o texto "Animais resgatados". Se a contagem chegar a 5, o jogador ganha, a tela de vitória é ativada e o cursor do mouse é destravado.
<br>

# Cubo Susto

``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public class CuboSusto : MonoBehaviour
{
    public GameObject susto;
   private void OnTriggerEnter(Collider other) 
   {
     if(other.gameObject.CompareTag("guarda"))
     {
        StartCoroutine(Susto());
     }
   }

   private IEnumerator Susto()
   {
     susto.SetActive(true);
     yield return new WaitForSeconds(1);
     susto.SetActive(false);

   }
}


```
Quando o cubo colide com o guarda começa uma corrotina para dar um pequeno susto ativando e desativando a imagem do lobo.<br>

# Distância Animal

``` C#
using UnityEngine;
using TMPro; 

public class DistanciaAnimal : MonoBehaviour
{
    public TextMeshProUGUI distanceText; // Referência ao componente TextMeshPro para mostrar a distância
    private Transform player; // Referência ao jogador
    public Transform fimlabirinto;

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
        else if (fimlabirinto != null)
        {
             // Se nenhum animal for encontrado, calcula a distância do jogador até o ponto de referência
            float distanceToReferencia = Vector3.Distance(player.position, fimlabirinto.position);

            // Exibe a distância até o ponto de referência no TextMeshPro
            distanceText.text = "Final labirinto: " + Mathf.Round(distanceToReferencia) + " metros";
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

Ele pega o objeto com tag mais próxima do Player calcula sua distância e mostra na tela.<br>
# Porta Abre

``` C#
using System.Collections;
using System.Collections.Generic;
using UnityEngine;
using UnityEngine.UI;

public class AbrirPorta2 : MonoBehaviour
{
    public Transform porta; // Referência ao objeto da porta
    public GameObject txtCliqueF;
    public float velocidadeRotacao = 2f; // Velocidade da rotação
    [Header("0 = x | 1 = y | 2 = z")]
    public float[] rotacao;
    private bool portaAberta = false;
    private bool podeAbrir = false;
    private Quaternion rotacaoFinal;

    void Update()
    {
        if (Input.GetKeyDown(KeyCode.F) && !portaAberta && podeAbrir) // Usa a tecla 'F' para abrir a porta
        {
            rotacaoFinal = porta.rotation * Quaternion.Euler(rotacao[0], rotacao[1], rotacao[2]);
            txtCliqueF.SetActive(false);
            // Adiciona 90 graus na rotação atual
            StartCoroutine(Abrir());
        }
    }

    IEnumerator Abrir()
    {
        portaAberta = true;
        Quaternion rotacaoInicial = porta.rotation;
        float tempo = 0f;

        // Anima a rotação suavemente até a rotação final (90 graus adicionados)
        while (tempo < 1f)
        {
            porta.rotation = Quaternion.Slerp(rotacaoInicial, rotacaoFinal, tempo);
            tempo += Time.deltaTime * velocidadeRotacao;
            yield return null;
        }

        porta.rotation = rotacaoFinal; // Certifica que a rotação final seja precisa
    }

    private void OnTriggerStay(Collider other)
    {
        if (other.gameObject.CompareTag("guarda") && !portaAberta)
        {
            podeAbrir = true;
            txtCliqueF.SetActive(true);
        }
    }

    private void OnTriggerExit(Collider other)
    {
        if (other.gameObject.CompareTag("guarda") && !portaAberta)
        {
            podeAbrir = false;
            txtCliqueF.SetActive(false);
        }
    }
}


```
Se o Player está dentro da área de colisão ativa uma mensagem para abrir a porta, ao clicar 'F' inicia a corrotina para abrir aborta onde ela vai da rotação inicial até a rotação final em um determinado tempo, simulando uma animação.