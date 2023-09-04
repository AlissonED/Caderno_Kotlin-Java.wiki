## Olá mundo com java

### Preparação para o desenvolvimento do arquivo .java

1. Acessar o site de download do software no seguinte link https://sourceforge.net/projects/drjava/

2. Depois de baixar e instalar o software é preciso checar a intalação do JDK que é o kit de desenvolvimento em Java e do JRE que é o ambiente de execução para verificar se estão instalados basta abrir o powersheel e digitar "java -version" para ver a versão do java e depois digitar "javac -version". Em caso de já estar instalado a saída do powersheel vai ser a seguinte

![java](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/271927a7-f533-46a5-a22f-76c26e3f3cd3)

### Criação do arquivo

1. Abrindo o Dr.Java é necessário criar um arquivo e salvá-lo com o mesmo nome da classe principal seguido do .Java, depois de criado o arquivo adicione o seguinte código 
 
                 public class Main {
                     public static void main(String[] args) {
                     System.out.println("Olá mundo");
                   }
                 }

* Nesse código o public class Main define uma classe chamada "Main".  A palavra-chave "public" indica que a classe é acessível a partir de qualquer lugar.

* O public static void main(String[] args) é o método principal do programa. Em Java, todos os programas devem ter um método main como ponto de entrada. Este método é onde a execução do programa começa. Ele é declarado como "public" para que possa ser acessado de fora da classe, "static" para que possa ser chamado sem criar uma instância da classe, e "void" porque não retorna nenhum valor. Os parâmetros entre parênteses (String[] args) permitem que você passe argumentos de linha de comando para o programa, mas neste caso, não estamos usando esses argumentos.

### Execução do arquivo

1. Depois de todos os passos até o momento concluídos é preciso compilar o arquivo para depois executa-lo e para compilar ele é preciso abrir o PowerSheel e acessar a página em que se encontra o arquivo .java. Lembrando que o comando ls no PowerSheel lista as pastas e o comando cd seguido do nome da pasta abre ela.

2. Após ter acessado a pasta em que se encontra o arquivo digite o código "javac Main.java"

3. Depois de compilado o arquivo volte ao Dr.Java e aperte F2 para rodar o programa se tudo estiver correto a saída no seu console será essa : 

![java](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/91a3ed76-c005-4e40-af73-e83c7e3fd864)


 
 
 

## Variáveis Java
- Existem muitos tipos de variaveis java entre elas podem ser citadas as seguintes:

1. String: Armazena texto, como "Hello". Os valores de String são cercados por aspas duplas, por exemplo, String nome = "Alice";.

2. int: Armazena números inteiros, sem casas decimais, como 123 ou -123, por exemplo, int idade = 25;.

3. float: Armazena números de ponto flutuante, com casas decimais, como 19.99 ou -19.99, por exemplo, float preco = 19.99f;.

4. char: Armazena caracteres únicos, como 'a' ou 'B'. Os valores de char são cercados por aspas simples, por exemplo, char letra = 'A';.

5. boolean: Armazena valores com dois estados: true (verdadeiro) ou false (falso), por exemplo, boolean estaChovendo = false;.

6. double: Armazena números de ponto flutuante de precisão dupla, com casas decimais, similar ao float, mas com maior precisão, por exemplo, double altura = 1.75;.

7. long: Armazena números inteiros longos, sem casas decimais, mas com uma faixa maior do que int, por exemplo, long populacaoMundial = 7766000000L;.

8. byte: Armazena números inteiros pequenos, limitados a 8 bits, por exemplo, byte valor = 42;.

9. short: Armazena números inteiros curtos, limitados a 16 bits, por exemplo, short numero = 1000;.

10. char[]: Armazena uma sequência de caracteres como uma matriz de caracteres, por exemplo, char[] letras = {'H', 'e', 'l', 'l', 'o'};.

11. int[]: Armazena uma sequência de números inteiros como uma matriz de inteiros, por exemplo, int[] numeros = {1, 2, 3, 4, 5};.

### Exemplo de uso das variáveis

- Para isso podemos usar o "Hello world com java" Subistituindo apenas o código daquele exemplo para o código : 

         public class Main {
          public static void main(String[] args) {
           String texto = "Olá mundo";
           System.out.println(texto);
          }
         }

- Nesse código ao invés de enviar o código direto para o console nos atribuímos o texto para a variável texto que é do tipo String e depois exibimos a variável no console

- Usando esse código conseguimos a seguinte saída no console

![java](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/fe168f95-97f1-4ae1-a163-0c8a13896be3)
