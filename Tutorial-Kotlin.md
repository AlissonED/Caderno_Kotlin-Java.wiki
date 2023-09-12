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
