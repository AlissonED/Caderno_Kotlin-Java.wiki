## Tutorial Hello World Kotlin

Para esse tutorial vamos usar o Replit para rodar o código

- Primeiramente vamos criar um arquivo para inserir o seguinte código 

         fun main() {println("Olá mundo")}

- Esse código usa o println para exibir no console o texto "Olá mundo", que fica da seguinte forma no Replit : 



    ![kotlin1](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/e5c3d528-3cbb-4b5d-8220-f261ded7699e)




## Tutorial - criar variável

- Para criar a uma variável podem ser usados uma dessas linhas de código 

         val variávelNome = value

         var variávelNome = value

- Ambos os códigos criam a variávelNome e atribuem o value a eles. Mas com uma diferença, as variáveis ​​declaradas com a var palavra-chave podem ser alteradas/modificadas , enquanto as val variáveis ​​não .




## Tutorial Calculadora - soma

- Inicialmente precisamos criar as variáveis e pedir que o usuário as preencha, para isso vamos usar o seguinte código

                          print("Digite o valor de numero1: ")
                          var numero1 = readLine()?.toIntOrNull() ?: 0
                          println(numero1)

  Esse código cria a variável numero 1 e pega a entrada do usuário. Para pegar o segundo numero basta repetir o código com outra variavel.

- Depois para fazer as contas vamos utilizar o seguinte código

                  var resultado: Int
                  resultado = numero1 + numero2
                  println(resultado)
  
                 println("A soma do n1 + n2 é: $resultado")

Esse código cria a variável do resultado e atribui a ela a soma dos dois números, para depois exibi-la.

- Se tudo der certo a saída será a seguinte:

   ![Kotlin](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/9d84ba7a-1bb1-4e2f-850f-58f104627344)


## Tutorial - When

- O código a seguir é um exemplo do uso do when com kotlin


         print("Digite o número correspondente ao dia de hoje: ");
         var dia = readLine()?.toIntOrNull() ?: 0;
         val result = when (dia) {
           1 -> "Domingo"
           2 -> "Segunda"
           3 -> "Terça"
           4 -> "Quarta"
           5 -> "Quinta"
           6 -> "Sexta"
           7 -> "Sábado"
          else -> "Dia inválido."
         }
         println("Hoje é " + result)
 

- O código acima pede ao usuário para que insira um dia da semana de um 1 a 7 e depois baseado nisso o código passa por escrito o dia da semana correspondente ao número informado.

- A saída de código ficara de jeito 

![Kotlin](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/b5d06573-0fc7-46da-abbe-3c42a58e895f)


## Tutorial - Funções


### 1. Função sem retorno

- A seguir temos um exemplo de função que não possui retorno.
                       
                     fun olaMundo(){
                        println("olá");
                     }

- Essa função pode ser chamada na função main com o seguinte código.

                     fun main(){
                        olaMundo();
                     }

- O println da função retorna um simples "Olá".




### 2. Função com parametros em string

- A seguir temos um exemplo de função que recebe um parâmetro de tipo string.
                       
                     fun parametros(nome: String){
                        println(nome + " Doe");
                     }

- Essa função pode ser chamada na função main com o seguinte código.

                     fun main(){
                          parametros("nome 1");
                     }

- O println da função retorna a string enviada, que no caso foi o "nome 1" e concatena com o texto na função que é o " Doe". Para depois dar a saída "nome 1 Doe".



### 3. Função com parametros em string e int.

- A seguir temos um exemplo de função que recebe um parâmetro de tipo string e um do tipo int.
                       
                    fun nomeIdade(nome: String, idade: Int) {
                      println(nome + " tem " + idade + " anos")
                    }

- Essa função pode ser chamada na função main com o seguinte código.

                     fun main(){
                         nomeIdade("nome 4", 20);
                     }

- O println da função retorna a string do nome enviada juntamente a idade em número, que no caso a string foi o "nome ", o int "20" e concatena com o texto na função que é o . Para depois dar a saída "nome 4 tem 20 anos".





### 4. Função com parametros em int.

- A seguir temos um exemplo de função que recebe dois perametros do tipo int.
                       
                      fun soma(num1: Int, num2: Int){
                        println(num1 + num2);
                      }

- Essa função pode ser chamada na função main com o seguinte código.

                     fun main(){
                        soma(20,25);
                     }

- O println da função retorna a soma dos valores em inteiro que são 20 e 25. Para depois dar a saída "45".


### 5. Função com retorno em int

- A seguir temos um exemplo de função que recebe um parâmetro do tipo int e um retorno também em int.

                    fun funcaoRetorno(x: Int): Int {
                       return (x + 5)
                    }
- Aqui temos uma função chamada funcaoRetorno que recebe um parâmetro x do tipo Int e retorna um valor do tipo Int. A função faz o seguinte:

- fun funcaoRetorno(x: Int): Declaração da função funcaoRetorno que recebe um parâmetro x do tipo Int.

- return (x + 5): Esta linha dentro da função calcula a soma de x com 5 e retorna o resultado como um valor do tipo Int.

- Portanto, se você chamar funcaoRetorno(10), ela retornará 15, porque 10 + 5 é igual a 15. Essa função basicamente adiciona 5 ao valor de entrada x e retorna o resultado como um valor Int.

### 6. Função com retorno em double

- A seguir temos um exemplo de função que recebe dois parâmetros do tipo double, divide eles e retorna o resultado.

                fun divide(x: Double, y: Double): Double {
                     return (x / y)
                }

- Neste código, temos uma função chamada divide que aceita dois parâmetros, x e y, ambos do tipo Double. O propósito dessa função é calcular a divisão desses dois números e retornar o resultado como um valor do tipo Double.

- Aqui está a explicação passo a passo:

- fun divide(x: Double, y: Double): Isso define a função divide. A palavra-chave fun indica que estamos declarando uma função. Ela recebe dois parâmetros, x e y, ambos do tipo Double.

- return (x / y): Dentro do corpo da função, temos essa linha de código. Ela calcula a divisão dos valores de x por y usando o operador / e, em seguida, retorna o resultado como um valor do tipo Double.

- Portanto, quando chamamos essa função com, por exemplo, divide(10.0, 2.0), ela calculará 10.0 / 2.0, que é igual a 5.0. O resultado é então retornado como um valor Double.