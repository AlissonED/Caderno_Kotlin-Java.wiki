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


1. Função sem retorno

- A seguir temos um exemplo de função que não possui retorno.
                       
                     fun olaMundo(){
                     println("olá");
                     }

- Essa função pode ser chamada na função main com o seguinte código.

                     fun main(){
                     olaMundo();
                     }