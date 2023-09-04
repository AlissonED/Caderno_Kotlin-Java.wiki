## Hello world com java

### Preparação para o desenvolvimento do arquivo .java

1. Acessar o site de download do software no seguinte link https://sourceforge.net/projects/drjava/

2. Depois de baixar e instalar o software é preciso checar a intalação do JDK que é o kit de desenvolvimento em Java e do JRE que é o ambiente de execução para verificar se estão instalados basta abrir o powersheel e digitar "java -version" para ver a versão do java e depois digitar "javac -version". Em caso de já estar instalado a saída do powersheel vai ser a seguinte

![java](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/271927a7-f533-46a5-a22f-76c26e3f3cd3)

### Criação do arquivo

1. Abrindo o Dr.Java é necessário criar um arquivo e salvá-lo com o mesmo nome da classe principal seguido do .Java, depois de criado o arquivo adicione o seguinte código 
 
                 public class Main {
                     public static void main(String[] args) {
                     System.out.println("Hello World");
                   }
                 }

* Nesse código o public class Main define uma classe chamada "Main".  A palavra-chave "public" indica que a classe é acessível a partir de qualquer lugar.

* O public static void main(String[] args) é o método principal do programa. Em Java, todos os programas devem ter um método main como ponto de entrada. Este método é onde a execução do programa começa. Ele é declarado como "public" para que possa ser acessado de fora da classe, "static" para que possa ser chamado sem criar uma instância da classe, e "void" porque não retorna nenhum valor. Os parâmetros entre parênteses (String[] args) permitem que você passe argumentos de linha de comando para o programa, mas neste caso, não estamos usando esses argumentos.

### Execução do arquivo

1. Depois de todos os passos até o momento concluídos é preciso compilar o arquivo para depois executa-lo e para compilar ele é preciso abrir o PowerSheel e acessar a página em que se encontra o arquivo .java. Lembrando que o comando ls no PowerSheel lista as pastas e o comando cd seguido do nome da pasta abre ela.

2. Após ter acessado a pasta em que se encontra o arquivo digite o código "javac Main.java"

3. Depois de compilado o arquivo volte ao Dr.Java e aperte F2 para rodar o programa se tudo estiver correto a saída no seu console será essa : 

![java](https://github.com/AlissonED/Caderno_Kotlin-Java/assets/108416106/144bba77-a711-46da-aabb-45fd70c42768)





## Variáveis Java