 # **Competências**
 * ## **Criar projeto Spring Boot**

 ****Para criar um projeto Spring Boot, siga as etapas abaixo:****

  **Passo 1**: Configuração do ambiente

 > Certifique-se de ter o ambiente de desenvolvimento Java configurado corretamente. Você precisará ter o JDK (Java Development Kit) instalado em seu sistema.

 **Passo 2**: Inicialização do projeto

> Existem várias maneiras de inicializar um projeto Spring Boot. Uma opção é usar o Spring Initializr, que é uma ferramenta online fornecida pela Spring para criar projetos Spring Boot personalizados com base nas suas necessidades. Siga os passos abaixo para criar um projeto Spring Boot usando o Spring Initializr:

 > 1. Acesse o site do Spring Initializr: [https://start.spring.io/](https://start.spring.io/).
 > 2. Selecione as configurações do projeto, como a versão do Spring Boot, a linguagem de programação (Java ou Kotlin), as dependências necessárias e o sistema de compilação (Maven ou Gradle).
 > 3. Clique no botão "Generate" para baixar o arquivo ZIP do projeto.

 **Passo 3**: Importar o projeto

 > Após baixar o arquivo ZIP do projeto, descompacte-o em uma pasta de sua escolha. Em seguida, importe o projeto em sua IDE de desenvolvimento. As etapas para importar o projeto podem variar dependendo da IDE que você está usando. Aqui estão algumas IDEs populares e como importar o projeto nelas:

 > - IntelliJ IDEA: Abra o IntelliJ IDEA, vá em "File" > "Open" e selecione a pasta raiz do projeto.
 > - Eclipse: Abra o Eclipse, vá em "File" > "Import" > "Existing Gradle Project" (ou "Existing Maven Project") e selecione a pasta raiz do projeto.

 **Passo 4**: Estrutura do projeto

 > Após importar o projeto, você verá a estrutura básica de um projeto Spring Boot. Geralmente, você terá a seguinte estrutura de pastas e arquivos:

 ```
 - src
   - main
     - java
       - com
         - exemplo
           - Application.java
      - resources
       - application.properties (ou application.yml)
  - test
    - java
      - com
        - exemplo
          - ApplicationTests.java
- pom.xml (para projetos Maven) ou build.gradle (para projetos Gradle)
 ```

 > A classe `Application.java` é a classe principal do projeto que inicia a aplicação Spring Boot. O arquivo `application.properties` ou `application.yml` contém as configurações da aplicação, como as configurações do banco de dados, as portas do servidor, entre outras. Os arquivos de teste estão na pasta `test`.

 **Passo 5**: Executar o projeto

> Depois de importar o projeto, você pode executá-lo. Dependendo da IDE que você está usando, você pode executar o projeto clicando com o botão direito na classe `Application.java` e selecionando a opção "Run" ou "Run as Spring Boot App". Outra opção é executar o projeto por linha de comando usando o Maven ou o Gradle.

 > Ao executar o projeto, a aplicação Spring Boot será inicializada e estará pronta para receber requisições.

 > Espero que este guia básico tenha ajudado a criar um projeto Spring Boot. A partir daqui, você pode começar a adicionar suas classes, controladores, serviços, etc., de acordo com os requisitos do seu projeto.****

* ## **Criar monorepo Git**

Para criar um monorepo Git, siga as etapas abaixo:

Passo 1: Inicialização do repositório

> 1. Abra o terminal ou a linha de comando na pasta raiz do seu projeto.
> 2. Execute o seguinte comando para inicializar um novo repositório Git:

```
git init
```

Passo 2: Organização das pastas

> 1. No seu projeto, organize as diferentes partes em subpastas.
   Por exemplo, se você tem dois projetos A e B, crie duas subpastas dentro do seu repositório para cada um deles:

```
meu-monorepo/
  - projeto-a/
  - projeto-b/
```

Passo 3: Adicionar arquivos

> 1. Dentro de cada subpasta, adicione os arquivos relevantes ao projeto usando o comando `git add`.
   Por exemplo:

```
cd projeto-a/
git add .
```

2. Repita o mesmo processo para o projeto B:

```
cd ../projeto-b/
git add .
```

Passo 4: Commit inicial

> 1. Faça o commit dos arquivos adicionados usando o comando `git commit`.
   Por exemplo:

```
git commit -m "Commit inicial do projeto A"
```

> 2. Repita o mesmo processo para o projeto B:

```
cd ../projeto-b/
git commit -m "Commit inicial do projeto B"
```

Passo 5: Criação de um repositório remoto

> 1. Crie um repositório remoto em um serviço de hospedagem Git, como GitHub, GitLab ou Bitbucket.
> 2. Siga as instruções fornecidas pelo serviço de hospedagem para criar um novo repositório vazio.

Passo 6: Vinculação do repositório remoto

> 1. No terminal, adicione o URL do repositório remoto como um novo remote usando o comando `git remote add`.
   Por exemplo:

```
git remote add origin <URL do repositório remoto>
```

> 2. Verifique se o remote foi adicionado corretamente usando o comando `git remote -v`.

Passo 7: Push dos commits

> 1. Faça o push dos commits locais para o repositório remoto usando o comando `git push`.
   Por exemplo:

```
git push origin master
```

> 2. Repita o mesmo processo para o projeto B:

```
cd ../projeto-b/
git push origin master
```

> Agora você tem um monorepo Git configurado com dois projetos diferentes. Você pode continuar trabalhando em cada projeto individualmente dentro do monorepo, fazendo commits e pushes para o repositório remoto conforme necessário.

> Lembre-se de adaptar as etapas às suas necessidades, adicionando ou removendo projetos e organizando as pastas conforme a estrutura do seu monorepo.

* ## Organizar o projeto em camadas Web Service

> Ao organizar um projeto em camadas para desenvolvimento de um Web Service, é comum utilizar a arquitetura MVC (Model-View- Controller) ou uma variação dela, como a arquitetura MVVM (Model-View-ViewModel) ou a arquitetura em camadas. Aqui está uma forma de organizar o projeto em camadas utilizando a arquitetura em camadas:

> 1. Camada de Apresentação (Controller):
   > - Responsável por receber as requisições HTTP e gerenciar o fluxo de dados entre a interface de usuário e as outras camadas.
   > - Contém os controladores (ou classes de controle) que definem as rotas e tratam as requisições.
   > - Utiliza frameworks como Spring MVC ou Spring WebFlux para lidar com as requisições e respostas HTTP.

> 2. Camada de Negócios (Service):
   > - Responsável por implementar a lógica de negócios da aplicação.
   > - Contém as classes de serviço que encapsulam a lógica de processamento e interagem com a camada de persistência.
   > - Pode realizar validações, cálculos e operações de negócios antes de enviar os dados para a camada de persistência.
   > - Dependendo da complexidade da aplicação, pode ser dividida em subcamadas, como serviços de domínio e serviços de aplicação.

> 3. Camada de Persistência (Repository):
   > - Responsável por interagir com a camada de armazenamento de dados (banco de dados, API externa, arquivo, etc.).
   > - Contém as interfaces ou classes de repositório que definem as operações de leitura e gravação nos dados.
   > - Utiliza frameworks como Spring Data JPA ou Hibernate para simplificar o acesso e manipulação dos dados.

> 4. Camada de Transferência de Dados (DTO):
   > - Responsável por definir os objetos de transferência de dados entre as camadas.
   > - Contém classes de DTO (Data Transfer Object) que representam as estruturas de dados que são enviadas ou recebidas pela aplicação.
   > - Os DTOs são usados para evitar a exposição direta dos objetos de domínio nas interfaces de comunicação, fornecendo uma > estrutura simplificada e independente.

> Essa é uma forma básica de organizar um projeto em camadas para um Web Service. É importante ressaltar que a estrutura pode variar de acordo com a complexidade e os requisitos do projeto. Além disso, é possível adicionar outras camadas, como camadas de segurança, caching, autenticação, entre outras, dependendo das necessidades da aplicação.

![Camadas Web Service](https://github.com/JuniorDaliessi/dscatalog/blob/01-crud/img/web_service.jpg)
[Video: back end, front end, padrão camadas, mvc, rest](https://www.youtube.com/watch?v=b8uLFfzcVQ8)

* * ### **Controlador REST**

  > Na arquitetura REST (Representational State Transfer), que é um estilo de arquitetura para sistemas distribuídos, os recursos são um dos principais conceitos. Recursos são entidades que são identificadas por um URI (Uniform Resource Identifier) e podem ser manipuladas por meio de métodos HTTP, como GET, POST, PUT, DELETE, entre outros.
  >
  > O recurso é um conceito abstrato que representa algo que o cliente deseja acessar ou manipular, como um usuário, uma mensagem, uma imagem, etc. Já o Controller REST é uma implementação concreta que é responsável por gerenciar as requisições recebidas pelo servidor para esses recursos.
  >
  > O Controller REST é responsável por receber as requisições HTTP, extrair as informações necessárias dos cabeçalhos, corpo da mensagem ou parâmetros da URL, processar essas informações e encaminhar a requisição para a camada de negócio (business logic) da aplicação, que é responsável por manipular os dados e retornar uma resposta adequada.
  >
  > Em resumo, enquanto o recurso é um conceito abstrato que representa uma entidade que pode ser acessada ou manipulada por meio de um URI, o Controller REST é uma implementação concreta que é responsável por gerenciar as requisições HTTP para esses recursos, manipular os dados e retornar as respostas adequadas.
  >
  > 

* * ### **Camada de Srviço (Service)**

  > A camada de serviço, ou service layer, é uma camada da arquitetura de um web service que contém a lógica de negócios da aplicação. Ela é responsável por receber as solicitações dos controladores (controllers) e coordenar as operações necessárias para atender a essas solicitações.
  >
  > Em geral, a camada de serviço é a camada intermediária entre a camada de controle e a camada de acesso a dados (data access layer). Ela pode chamar os métodos de acesso a dados para recuperar informações do banco de dados, manipular essas informações e enviar a resposta de volta para os controladores.
  >
  > A camada de serviço também pode executar outras tarefas importantes, como validação de dados de entrada, aplicação de regras de negócios e tratamento de exceções. Ela pode usar outras camadas da aplicação, como a camada de segurança ou a camada de cache, para cumprir suas funções.
  >
  > Em resumo, a camada de serviço é uma camada crucial na arquitetura de um web service, pois ela contém a lógica de negócios da aplicação e é responsável por garantir que as solicitações dos controladores sejam atendidas de maneira eficiente e eficaz.

* * ### **Acesso a dados (Repository)**

  > Com certeza! A camada de acesso a dados, ou data access layer, é responsável por interagir com o banco de dados ou qualquer outra fonte de dados externa usada pelo web service. Essa camada é geralmente implementada usando um padrão de projeto de persistência, como o padrão Repository.

  > Os repositórios, ou Repository, são classes que fornecem uma abstração da fonte de dados subjacente e permitem que a camada de serviço (ou outras camadas) interajam com o banco de dados ou outra fonte de dados sem precisar saber detalhes de como as operações de persistência são realizadas.

  > Os repositórios geralmente expõem métodos de consulta (como `find` ou `get`) e métodos de modificação (como `save` ou `delete`) que permitem que os serviços leiam e gravem dados na fonte de dados subjacente.

  > A camada de acesso a dados pode ser implementada usando vários frameworks ou bibliotecas, como o Spring Data JPA, que fornece uma maneira conveniente de criar repositórios com operações CRUD (Create, Read, Update, Delete) comuns.

  > Em resumo, a camada de acesso a dados é uma camada importante na arquitetura de um web service, pois ela permite que o serviço interaja com a fonte de dados subjacente de forma eficiente e eficaz, sem precisar conhecer detalhes de como as operações de persistência são realizadas.

* ## **Criar entidades**

Aqui está um exemplo de criação de entidades em Java usando o JPA (Java Persistence API):

> 1. Entidade `Product`:

```java
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // Outros atributos e relacionamentos

    // Getters e setters
}
```

> 2. Entidade `Category`:

```java
@Entity
@Table(name = "categories")
public class Category {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // Outros atributos e relacionamentos

    // Getters e setters
}
```

> No exemplo acima, as classes `Product` e `Category` são anotadas com `@Entity`, indicando que são entidades mapeadas para o > banco de dados. As anotações `@Table` especificam o nome das tabelas correspondentes no banco de dados.

> Cada entidade possui um identificador único, representado pela anotação `@Id`, juntamente com uma estratégia de geração automática de valor, indicada pela anotação `@GeneratedValue`.

> Além disso, você pode adicionar outros atributos e relacionamentos às entidades de acordo com as necessidades do seu domínio. Certifique-se de adicionar os getters e setters correspondentes para cada atributo.

> Lembre-se de ajustar o exemplo de acordo com o seu domínio e as necessidades específicas da sua aplicação.

* ## **Configurar perfil de teste do projeto**

Para configurar um perfil de teste em um projeto Java, você pode seguir os seguintes passos:

> 1. Crie um arquivo de propriedades específico para o perfil de teste. Por exemplo, crie um arquivo chamado `application-test.properties` na pasta `src/main/resources`. Neste arquivo, você pode definir configurações específicas para o perfil de teste. Por exemplo:

```properties
# Configurações de banco de dados para o perfil de teste
spring.datasource.url=jdbc:mysql://localhost/test_db
spring.datasource.username=test_user
spring.datasource.password=test_password

# Outras configurações específicas de teste
```

> 2. No arquivo de configuração principal do projeto, geralmente chamado de `application.properties` ou `application.yml`, você pode definir as configurações padrão do projeto. Por exemplo:

```properties
# Configurações de banco de dados padrão
spring.datasource.url=jdbc:mysql://localhost/main_db
spring.datasource.username=main_user
spring.datasource.password=main_password

# Outras configurações padrão
```

> 3. No arquivo de configuração de teste específico, como `application-test.properties`, você pode substituir as configurações padrão pelas configurações de teste. Por exemplo:

```properties
# Sobrescrevendo as configurações de banco de dados para o perfil de teste
spring.datasource.url=jdbc:h2:mem:testdb
spring.datasource.username=testuser
spring.datasource.password=testpassword

# Outras configurações específicas de teste
```

> 4. Para ativar o perfil de teste durante a execução dos testes, você pode usar a anotação `@ActiveProfiles` nos seus testes. Por exemplo:

```java
@ActiveProfiles("test")
public class MeuTeste {
    // Testes aqui
}
```

> Ao executar os testes, o Spring Boot carregará as configurações do perfil de teste definidas no arquivo `application- test.properties` e sobrescreverá as configurações padrão.

> Certifique-se de que a configuração de teste esteja corretamente configurada no arquivo `pom.xml` ou `build.gradle` do seu projeto para permitir a execução dos testes com o perfil de teste ativado.

> Essas são apenas diretrizes básicas para configurar um perfil de teste em um projeto Java com Spring Boot. Você pode ajustar as configurações e arquivos conforme necessário, dependendo das suas necessidades específicas.

* ## **Seeding da base de dados**

> Seeding de banco de dados é um processo utilizado para preencher o banco de dados com dados iniciais, geralmente para fins de desenvolvimento, testes ou demonstração. Esses dados podem ser utilizados para popular o banco com informações básicas que possam ser usadas para testar o comportamento do sistema em diferentes cenários ou para preencher o banco de dados com dados fictícios ou de exemplo que possam ser usados para demonstrar o funcionamento do sistema para os usuários.

> O processo de seeding geralmente é feito por meio de scripts SQL ou por meio de código em alguma linguagem de programação que insere os dados diretamente no banco de dados.

> No contexto de uma aplicação Spring Boot, é possível utilizar a classe CommandLineRunner para executar o processo de seeding automaticamente ao iniciar a aplicação. Através desse mecanismo, é possível chamar o serviço de uma determinada entidade que se encarregará de popular o banco de dados com os dados iniciais.

* ## **Criar web services REST**

Para criar Web Services REST em um projeto Spring Boot, seguindo a estrutura de camadas e utilizando a classe DTO, siga os passos abaixo:

>  1. Configure o ambiente:
   > - Certifique-se de ter o Java JDK instalado em sua máquina.
   > - Instale o Spring Boot, que facilitará a criação e configuração do projeto.
   > - Escolha a IDE de sua preferência, como o Eclipse, IntelliJ IDEA ou Visual Studio Code, e configure-a para desenvolvimento Java.

> 2. Crie um novo projeto Spring Boot:
   > - Utilize a IDE para criar um novo projeto Spring Boot.
   > - Defina as configurações básicas do projeto, como o nome, o pacote base e as dependências necessárias.

> 3. Defina as entidades de domínio:
   > - Crie as classes de modelo que representarão as entidades do seu sistema.
   > - Anote as classes com as anotações apropriadas, como `@Entity`, `@Table` e `@Id`, para mapeamento do modelo em um banco de dados.

> 4. Crie as classes DTO (Data Transfer Object):
   > - Crie as classes DTO que serão responsáveis por transportar os dados entre as camadas do aplicativo.
   > - Essas classes devem conter os atributos relevantes para cada operação específica.
   > - Utilize as anotações `@Data` e `@NoArgsConstructor` do projeto Lombok para gerar automaticamente getters, setters e construtores vazios.

> 5. Crie os repositórios:
   > - Crie interfaces de repositório estendendo a interface `JpaRepository` do Spring Data JPA.
   > - Utilize anotações como `@Repository` e `@Autowired` para gerenciar a injeção de dependência.

> 6. Implemente os serviços:
   > - Crie classes de serviço que definem a lógica de negócio e manipulam os dados das entidades.
   > - Utilize as anotações `@Service` e `@Autowired` para gerenciar a injeção de dependência nos serviços.
   > - Faça a conversão entre as entidades e as classes DTO ao interagir com o repositório.

> 7. Crie os controladores REST:
   > - Crie classes de controlador que serão responsáveis por definir as rotas e manipular as requisições HTTP.
   > - Utilize a anotação `@RestController` para indicar que a classe é um controlador REST.
   > - Mapeie os métodos com as anotações apropriadas, como `@GetMapping`, `@PostMapping`, `@PutMapping` e `@DeleteMapping`, para definir as rotas e os verbos HTTP correspondentes.
   > - Utilize as anotações `@PathVariable` e `@RequestBody` para receber parâmetros de rota e corpo de requisição, respectivamente.
   > - Utilize a classe DTO para transportar os dados entre o controlador e o serviço.
   > - Faça a conversão entre a entidade e a classe DTO no controlador.

> 8. Execute o projeto:
   > - Inicie o servidor embutido do Spring Boot para executar a aplicação.
   > - Teste os endpoints do Web Service REST utilizando ferramentas como o Postman ou o cURL.

> Esses são os passos básicos para criar Web Services REST em um projeto Spring Boot. É importante lembrar de configurar corretamente as dependências, como o Spring Web, Spring Data JPA e o driver do banco de dados, de acordo com as necessidades do seu projeto. Além disso, você também pode adicionar recursos adicionais, como autenticação, autorização e validação de entrada, conforme necessário.

* * ### **Parâmetros de rota @PathVariable**

> A anotação `@PathVariable` é usada para mapear um parâmetro de rota em um método de um controlador REST. Ela indica que o valor do parâmetro será extraído da parte variável da URL da requisição.

> Por exemplo, considerando a seguinte rota `/categories/{id}`, onde `{id}` é o parâmetro de rota que representa o ID da categoria, podemos usar `@PathVariable` para receber esse ID como parâmetro em um método do controlador.

Exemplo de uso:

```java
@GetMapping("/categories/{id}")
public ResponseEntity<CategoryDTO> getCategoryById(@PathVariable Long id) {
 // Lógica para obter a categoria pelo ID
 // ...
 return ResponseEntity.ok().body(categoryDTO);
}
```

> Nesse exemplo, o valor do parâmetro `{id}` na URL será atribuído ao parâmetro `id` do método `getCategoryById()`. Assim, quando uma requisição for feita para `/categories/1`, o valor `1` será passado como argumento para o parâmetro `id` do método.

> A anotação `@PathVariable` também permite a especificação de um nome diferente para o parâmetro em relação ao nome na URL.

 Por exemplo:
```java
@GetMapping("/categories/{categoryId}")
public ResponseEntity<CategoryDTO> getCategoryById(@PathVariable("categoryId") Long id) {
 // Lógica para obter a categoria pelo ID
 // ...
 return ResponseEntity.ok().body(categoryDTO);
}
```

> Nesse caso, o valor do parâmetro `{categoryId}` na URL será atribuído ao parâmetro `id` do método `getCategoryById()`. O nome do parâmetro na URL não precisa coincidir com o nome do parâmetro no método, mas é recomendado para facilitar a compreensão do código.

> É importante observar que o tipo do parâmetro `@PathVariable` deve ser compatível com o tipo do valor na URL da rota. No exemplo acima, o tipo do parâmetro é `Long` porque o ID é esperado como um número inteiro.

* * ### **Parâmetros de requisição @RequestParam**

> A anotação `@RequestParam` é usada para mapear parâmetros de requisição em um método de um controlador REST. Ela indica que o valor do parâmetro será extraído dos parâmetros da requisição HTTP.

> Por padrão, a anotação `@RequestParam` espera que o parâmetro esteja presente na requisição. Se nenhum valor for fornecido para o parâmetro, será lançada uma exceção `MissingServletRequestParameterException`. No entanto, podemos tornar o parâmetro opcional usando o atributo `required` da anotação.

Exemplo de uso:
```java
@GetMapping("/categories")
public ResponseEntity<List<CategoryDTO>> getCategoriesByType(@RequestParam String type) {
 // Lógica para obter as categorias por tipo
 // ...
 return ResponseEntity.ok().body(categoryDTOList);
}
```

> Nesse exemplo, estamos mapeando o parâmetro de requisição `type` usando `@RequestParam`. O valor desse parâmetro será extraído dos parâmetros da requisição HTTP. Por exemplo, uma requisição GET para `/categories?type=electronics` resultará no valor "electronics" sendo atribuído ao parâmetro `type` do método `getCategoriesByType()`.

> Podemos fornecer um valor padrão para um parâmetro opcional usando o atributo `defaultValue` da anotação `@RequestParam`.

> Exemplo de uso de parâmetro opcional com valor padrão:

```java
@GetMapping("/categories")
public ResponseEntity<List<CategoryDTO>> getCategoriesByType(
     @RequestParam(required = false, defaultValue = "all") String type) {
 // Lógica para obter as categorias por tipo
 // ...
 return ResponseEntity.ok().body(categoryDTOList);
}
```

> Nesse exemplo, o parâmetro `type` é opcional porque `required = false` está definido na anotação. Além disso, se nenhum valor for fornecido para o parâmetro, o valor padrão "all" será atribuído ao parâmetro.

> A anotação `@RequestParam` também permite especificar nomes diferentes para os parâmetros de requisição em relação aos nomes esperados. Por exemplo:

```java
@GetMapping("/categories")
public ResponseEntity<List<CategoryDTO>> getCategoriesByType(
     @RequestParam("categoryType") String type) {
 // Lógica para obter as categorias por tipo
 // ...
 return ResponseEntity.ok().body(categoryDTOList);
}
```

> Nesse caso, estamos mapeando o parâmetro de requisição `categoryType` usando `@RequestParam`. O valor desse parâmetro será extraído dos parâmetros da requisição HTTP. O nome do parâmetro na requisição não precisa coincidir com o nome do parâmetro no método, mas é recomendado para facilitar a compreensão do código.

> É importante observar que o tipo do parâmetro `@RequestParam` deve ser compatível com o tipo esperado para o valor do parâmetro na requisição. Por exemplo, se o valor do parâmetro for um número, o tipo do parâmetro deve ser numérico (por exemplo, `int`, `long`, `float`).


* * ### **Corpo de requisição @RequestBody**

> A anotação `@RequestBody` é usada para mapear o corpo de uma requisição HTTP para um objeto Java em um método de um controlador REST. Ela indica que o corpo da requisição será convertido automaticamente para o objeto especificado.

> Quando usamos `@RequestBody`, o conteúdo da requisição (geralmente em formato JSON) é desserializado automaticamente para um objeto Java correspondente. Isso é especialmente útil ao lidar com requisições POST ou PUT, onde os dados são enviados no corpo da requisição para criar ou atualizar recursos.

Exemplo de uso:

```java
@PostMapping("/categories")
public ResponseEntity<CategoryDTO> createCategory(@RequestBody CategoryDTO categoryDTO) {
 // Lógica para criar uma nova categoria com base nos dados recebidos no corpo da requisição
 // ...
 return ResponseEntity.created().body(createdCategoryDTO);
}
```

> Nesse exemplo, estamos usando `@RequestBody` para mapear o corpo da requisição para um objeto `CategoryDTO`. O conteúdo da requisição, que deve estar no formato JSON correspondente à estrutura do objeto `CategoryDTO`, será automaticamente convertido em um objeto `CategoryDTO` e atribuído ao parâmetro `categoryDTO` do método `createCategory()`.

> A anotação `@RequestBody` também pode ser usada para outros tipos de dados além de objetos DTO, como listas, arrays, etc. Além disso, é possível adicionar validações e restrições aos campos do objeto usando anotações como `@Valid` e outras > anotações de validação disponíveis no Spring Framework.

> É importante lembrar que o uso correto da anotação `@RequestBody` depende da estrutura e do formato dos dados enviados no corpo da requisição. Certifique-se de que o conteúdo da requisição esteja de acordo com a estrutura esperada pelo objeto Java para que a desserialização ocorra corretamente.