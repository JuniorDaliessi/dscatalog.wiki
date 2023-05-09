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


[[_TOSP_]]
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

* * ### **Resposta da requisição ResponseEntity**

> A classe `ResponseEntity` é usada para encapsular a resposta de um controlador REST em Spring. Ela permite definir o status HTTP, os cabeçalhos e o corpo da resposta.

> Ao retornar um objeto `ResponseEntity` em um método de um controlador REST, você tem mais controle sobre a resposta HTTP que será enviada de volta ao cliente. Você pode definir o código de status, os cabeçalhos da resposta e o corpo da resposta.

> Existem várias formas de criar um objeto `ResponseEntity`, dependendo do tipo de resposta que você deseja enviar. Alguns > exemplos comuns são:

> 1. Resposta vazia com status OK:

```java
return ResponseEntity.ok().build();
```

> 2. Resposta com objeto no corpo e status OK:

```java
CategoryDTO categoryDTO = new CategoryDTO("1", "Example Category");
return ResponseEntity.ok().body(categoryDTO);
```

> 3. Resposta com cabeçalhos personalizados:

```java
HttpHeaders headers = new HttpHeaders();
headers.add("Custom-Header", "Value");
return ResponseEntity.ok().headers(headers).body(categoryDTO);
```

> 4. Resposta com código de status específico:

```java
return ResponseEntity.status(HttpStatus.CREATED).body(categoryDTO);
```

> Além disso, a classe `ResponseEntity` possui diversos métodos úteis para manipular a resposta HTTP, como `created()`, `badRequest()`, `notFound()`, entre outros. Esses métodos ajudam a construir respostas comuns de forma mais conveniente.

> É importante notar que o uso de `ResponseEntity` é opcional. Se você não especificar explicitamente um `ResponseEntity` em um método de um controlador REST, o Spring fará uma inferência automática com base no valor retornado. Por exemplo, se você retornar um objeto, o Spring converterá automaticamente em uma resposta JSON com o status OK.

> Em resumo, a classe `ResponseEntity` permite personalizar a resposta HTTP retornada por um controlador REST em Spring, permitindo definir o status, os cabeçalhos e o corpo da resposta de forma flexível.

* ## **Padrão DTO**

> O Padrão DTO (Data Transfer Object) é um padrão de projeto de software que tem como objetivo principal a transferência de dados entre diferentes componentes de um sistema, como camadas de aplicação, serviços web ou APIs.

> O padrão DTO (Data Transfer Object) é um padrão de projeto utilizado para transferir dados entre diferentes camadas de uma aplicação ou entre sistemas distribuídos. Ele permite a encapsulação dos dados necessários para uma operação específica, evitando a exposição direta das entidades de domínio.

> Vamos considerar as classes de exemplo mencionadas anteriormente:

> 1. Classe de Entidade `Product`:

```java
@Entity
@Table(name = "products")
public class Product implements Serializable {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    private double price;

    // Getters e setters
}
```

> 2. Classe DTO correspondente `ProductDTO`:

```java
public class ProductDTO {
    private Long id;
    private String name;

    // Getters e setters
}
```

> No exemplo acima, a classe `Product` representa a entidade de domínio com todos os seus atributos anotados com as informações de persistência. Já a classe `ProductDTO` é um objeto simplificado que contém apenas os dados necessários para uma operação específica, como exibição de lista de produtos.

> Ao utilizar o padrão DTO, é possível definir diferentes classes DTO para diferentes operações, adaptando os dados conforme as necessidades. Por exemplo, se houver uma operação de listagem de produtos, é possível criar um DTO que contém apenas os atributos relevantes para essa operação, como o `ProductDTO` mencionado anteriormente.

> Dessa forma, quando a aplicação precisar transferir dados da camada de persistência para a camada de apresentação, em vez de transferir diretamente as entidades `Product`, podem-se utilizar os DTOs correspondentes, reduzindo a quantidade de dados transferidos e protegendo as entidades de domínio.

> O mapeamento entre as entidades e os DTOs pode ser feito manualmente ou por meio de bibliotecas de mapeamento, como o ModelMapper ou o MapStruct, para facilitar o processo de conversão de objetos.

> O uso do padrão DTO traz benefícios como a redução da quantidade de dados transferidos, a proteção dos objetos de domínio e a flexibilidade para adaptar os dados conforme as necessidades de cada operação. Além disso, ele facilita a manutenção e evolução da aplicação, pois as mudanças nas entidades de domínio não afetam diretamente os DTOs utilizados nas camadas superiores.

> É importante ressaltar que o uso de DTOs deve ser avaliado de acordo com as necessidades e complexidade da aplicação, sendo uma opção útil em casos onde há a separação clara entre as camadas e a necessidade de adaptar os dados transferidos.

* ## **CRUD completo**

> Para exemplificar um CRUD completo utilizando as classes mencionadas, vou fornecer um exemplo completo de um CRUD de categorias em um aplicativo.

> 1. Classe `CategoryResources` (Rest Controller):

```java
@RestController
@RequestMapping("/categories")
public class CategoryResources {

    @Autowired
    private CategoryService categoryService;

    @GetMapping
    public ResponseEntity<List<CategoryDTO>> findAll() {
        List<CategoryDTO> categories = categoryService.findAll();
        return ResponseEntity.ok().body(categories);
    }

    @GetMapping("/{id}")
    public ResponseEntity<CategoryDTO> findById(@PathVariable Long id) {
        CategoryDTO category = categoryService.findById(id);
        return ResponseEntity.ok().body(category);
    }

    @PostMapping
    public ResponseEntity<CategoryDTO> insert(@RequestBody CategoryDTO categoryDTO) {
        CategoryDTO createdCategory = categoryService.insert(categoryDTO);
        return ResponseEntity.created(URI.create("/categories/" + createdCategory.getId())).body(createdCategory);
    }

    @PutMapping("/{id}")
    public ResponseEntity<CategoryDTO> update(@PathVariable Long id, @RequestBody CategoryDTO categoryDTO) {
        CategoryDTO updatedCategory = categoryService.update(id, categoryDTO);
        return ResponseEntity.ok().body(updatedCategory);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> delete(@PathVariable Long id) {
        categoryService.delete(id);
        return ResponseEntity.noContent().build();
    }
}
```

> 2. Classe `CategoryService` (Service):

```java
@Service
public class CategoryService {

    @Autowired
    private CategoryRepository categoryRepository;

    public List<CategoryDTO> findAll() {
        List<Category> categories = categoryRepository.findAll();
        return categories.stream().map(CategoryDTO::new).collect(Collectors.toList());
    }

    public CategoryDTO findById(Long id) {
        Category category = categoryRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Category not found with ID: " + id));
        return new CategoryDTO(category);
    }

    public CategoryDTO insert(CategoryDTO categoryDTO) {
        Category category = new Category();
        category.setName(categoryDTO.getName());
        // ... outros atributos da categoria
        Category savedCategory = categoryRepository.save(category);
        return new CategoryDTO(savedCategory);
    }

    public CategoryDTO update(Long id, CategoryDTO categoryDTO) {
        Category category = categoryRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Category not found with ID: " + id));
        category.setName(categoryDTO.getName());
        // ... outros atributos da categoria
        Category updatedCategory = categoryRepository.save(category);
        return new CategoryDTO(updatedCategory);
    }

    public void delete(Long id) {
        Category category = categoryRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Category not found with ID: " + id));
        categoryRepository.delete(category);
    }
}
```

> 3. Classe `CategoryDTO` (DTO):

```java
public class CategoryDTO {

    private Long id;
    private String name;
    // ... outros atributos

    public CategoryDTO() {
    }

    public CategoryDTO(Category category) {
        this.id = category.getId();
        this.name = category.getName();
        // ... outros atributos
    }

    // getters e setters
}
```

> 4. Classe `CategoryRepository` (Repository):

```java
@Repository
public interface CategoryRepository extends JpaRepository<Category, Long> {
}
```

> Essas classes exemplificam um CRUD completo para operações de criação, leitura, atualização e exclusão de categorias em um aplicativo. Você pode fazer ajustes e adicionar validações de acordo com as necessidades do seu projeto. Além disso, é importante configurar corretamente as dependências e o ambiente de execução para que o CRUD funcione.

* ## **Tratamento de exceções**

> O tratamento de exceções em um controlador REST em Spring pode ser feito usando a anotação `@ExceptionHandler` em um método específico ou usando a anotação `@ControllerAdvice` para tratar exceções de forma global.

> 1. Tratamento de exceções específicas:

```java
@RestController
public class ExampleController {

    @GetMapping("/example")
    public ResponseEntity<String> exampleMethod() {
        // Código que pode gerar exceções
    }

    @ExceptionHandler(ExampleException.class)
    public ResponseEntity<String> handleExampleException(ExampleException ex) {
        // Tratamento específico para a exceção ExampleException
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Erro durante o processamento");
    }
}
```

> Nesse exemplo, o método `handleExampleException` é anotado com `@ExceptionHandler(ExampleException.class)`, indicando que ele trata a exceção `ExampleException`. Dentro do método, você pode implementar o tratamento específico para essa exceção e retornar uma resposta adequada.

> 2. Tratamento de exceções global:

```java
@ControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(Exception.class)
    public ResponseEntity<String> handleGlobalException(Exception ex) {
        // Tratamento global para exceções
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Erro durante o processamento");
    }
}
```

> Nesse exemplo, a classe `GlobalExceptionHandler` é anotada com `@ControllerAdvice`, indicando que ela trata exceções globalmente em todos os controladores. O método `handleGlobalException` é anotado com `@ExceptionHandler(Exception.class)`, indicando que ele trata qualquer exceção que ocorra. Dentro do método, você pode implementar o tratamento global para exceções e retornar uma resposta adequada.

> É importante ressaltar que o tratamento de exceções em controladores REST em Spring oferece flexibilidade para personalizar as respostas de erro de acordo com as suas necessidades. Você pode retornar diferentes códigos de status HTTP, mensagens de erro personalizadas e outros detalhes relevantes para o cliente da API.


* ## **Postman (coleções, ambientes)**

> O Postman é uma ferramenta amplamente utilizada para testar e documentar APIs. Ele permite enviar requisições HTTP para o seu serviço web e analisar as respostas. Duas funcionalidades-chave do Postman são as coleções e os ambientes, que ajudam a organizar e automatizar o processo de teste e documentação da API.

 **Coleções no Postman:**
> Uma coleção no Postman é um conjunto de requisições relacionadas que podem ser agrupadas para facilitar a execução e a organização. Você pode criar uma coleção para sua API e adicionar diferentes requisições, como GET, POST, PUT, DELETE, etc., juntamente com os parâmetros, cabeçalhos e corpo da requisição. As coleções podem ser exportadas e importadas em diferentes ambientes e compartilhadas com outros membros da equipe.

 **Ambientes no Postman:**
> Um ambiente no Postman é uma maneira de definir variáveis e valores que podem ser usados em suas requisições. Você pode criar um ambiente para cada ambiente em que sua API está sendo executada, como desenvolvimento, teste e produção. Por exemplo, você pode definir uma variável "baseURL" no ambiente para armazenar a URL base da sua API e usar essa variável em todas as suas requisições. Isso facilita a alteração da URL em um único lugar, em vez de atualizar todas as requisições individualmente.

> Com o uso de coleções e ambientes, você pode automatizar seus testes de API no Postman. Por exemplo, você pode definir diferentes ambientes para cada estágio do ciclo de vida da sua API e configurar scripts de teste nas requisições para verificar automaticamente as respostas e garantir que sua API esteja funcionando corretamente. Além disso, você pode gerar documentação automática da API com base nas requisições e exemplos fornecidos na coleção.

> O Postman oferece muitos recursos adicionais, como a capacidade de definir testes automatizados, simular respostas de servidor, compartilhar coleções com outros membros da equipe e gerar relatórios de teste. É uma ferramenta poderosa para o desenvolvimento e teste de APIs.

* ## **Dados de auditoria**

Para adicionar dados de auditoria em suas entidades, você pode seguir as etapas a seguir:

> 1. Adicionar campos de auditoria na sua entidade:

```java
import java.time.LocalDateTime;

@Entity
@Table(name = "categories")
public class Category implements Serializable {
    // ...

    @Column(name = "created_at")
    private LocalDateTime createdAt;

    @Column(name = "updated_at")
    private LocalDateTime updatedAt;

    // getters e setters

    @PrePersist
    public void prePersist() {
        this.createdAt = LocalDateTime.now();
        this.updatedAt = LocalDateTime.now();
    }

    @PreUpdate
    public void preUpdate() {
        this.updatedAt = LocalDateTime.now();
    }
}
```

> 2. Atualizar a classe `CategoryService` para definir as informações de auditoria:

```java
import org.springframework.stereotype.Service;

@Service
public class CategoryService {

    @Autowired
    private CategoryRepository categoryRepository;

    public CategoryDTO insert(CategoryDTO categoryDTO) {
        Category category = new Category();
        category.setName(categoryDTO.getName());
        // ... outros atributos da categoria
        // Configurar as informações de auditoria
        category.setCreatedAt(LocalDateTime.now());
        category.setUpdatedAt(LocalDateTime.now());
        Category savedCategory = categoryRepository.save(category);
        return new CategoryDTO(savedCategory);
    }

    public CategoryDTO update(Long id, CategoryDTO categoryDTO) {
        Category category = categoryRepository.findById(id)
                .orElseThrow(() -> new EntityNotFoundException("Category not found with ID: " + id));
        category.setName(categoryDTO.getName());
        // ... outros atributos da categoria
        // Atualizar as informações de auditoria
        category.setUpdatedAt(LocalDateTime.now());
        Category updatedCategory = categoryRepository.save(category);
        return new CategoryDTO(updatedCategory);
    }

    // ...
}
```

> Dessa forma, os campos `createdAt` e `updatedAt` serão preenchidos automaticamente antes de persistir uma nova entidade ou atualizar uma existente.

> Você também pode adicionar outros campos de auditoria, como o usuário responsável pela criação ou atualização, dependendo dos requisitos do seu sistema. Basta adicionar os campos relevantes na entidade e atualizar a lógica de preenchimento correspondente nos métodos `prePersist` e `preUpdate` ou em outros pontos relevantes, conforme necessário.

> Lembre-se de ajustar o exemplo de acordo com as suas necessidades e configurar corretamente as dependências e o ambiente de execução.
-

* ## **Paginação de dados**

    Para implementar a paginação de dados em uma aplicação, você pode seguir os passos a seguir:

> 1. Atualizar o método de consulta no `CategoryService` para adicionar suporte à paginação:

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.stereotype.Service;

@Service
public class CategoryService {

    @Autowired
    private CategoryRepository categoryRepository;

    public Page<CategoryDTO> findAll(Pageable pageable) {
        Page<Category> categories = categoryRepository.findAll(pageable);
        return categories.map(CategoryDTO::new);
    }

    // ...
}
```

> 2. Atualizar o método no `CategoryResources` para receber os parâmetros de paginação:

```java
import org.springframework.data.domain.Page;
import org.springframework.data.domain.Pageable;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
@RequestMapping("/categories")
public class CategoryResources {

    @Autowired
    private CategoryService categoryService;

    @GetMapping
    public ResponseEntity<Page<CategoryDTO>> findAll(Pageable pageable) {
        Page<CategoryDTO> categories = categoryService.findAll(pageable);
        return ResponseEntity.ok().body(categories);
    }

    // ...
}
```

> 3. Agora você pode usar os parâmetros de paginação ao fazer uma solicitação GET para a rota `/categories`. Você pode especificar os parâmetros de página, tamanho da página, classificação e muito mais. Aqui está um exemplo de URL com parâmetros de paginação:

```http
GET /categories?page=0&size=10&sort=name,asc
```

> Este exemplo solicita a primeira página com 10 categorias por página, ordenadas pelo nome em ordem crescente.

> Certifique-se de ajustar o exemplo de acordo com o seu código existente, incluindo a configuração correta das dependências e a definição adequada do ambiente de execução.

* ## **Associações entre entidades (N-N)**

> Quando lidamos com associações entre entidades muitos-para-muitos (N-N), geralmente precisamos usar uma tabela de junção para representar essa relação no banco de dados. Vou explicar como fazer isso utilizando um exemplo de associação entre as entidades `Product` e `Category`.

> 1. Definição das entidades:

```java
@Entity
@Table(name = "products")
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // Outros atributos e relacionamentos

    @ManyToMany
    @JoinTable(name = "product_category",
               joinColumns = @JoinColumn(name = "product_id"),
               inverseJoinColumns = @JoinColumn(name = "category_id"))
    private List<Category> categories;

    // Getters e setters
}

@Entity
@Table(name = "categories")
public class Category {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String name;

    // Outros atributos e relacionamentos

    @ManyToMany(mappedBy = "categories")
    private List<Product> products;

    // Getters e setters
}
```

> 2. Na entidade `Product`, usamos a anotação `@ManyToMany` para indicar o relacionamento muitos-para-muitos com a entidade `Category`. Também usamos a anotação `@JoinTable` para especificar a tabela de junção que será criada no banco de dados. É necessário fornecer os nomes das colunas que representam as chaves estrangeiras de cada entidade na tabela de junção.

> 3. Na entidade `Category`, usamos a anotação `@ManyToMany(mappedBy = "categories")` para indicar que o relacionamento muitos-para-muitos é mapeado pela propriedade `categories` na entidade `Product`. Isso significa que a tabela de junção será criada com base nas configurações feitas na entidade `Product`.

> 4. Com essa configuração, você pode realizar operações de associação entre `Product` e `Category`. Por exemplo, para associar um produto a uma categoria:

```java
Product product = productService.findById(productId);
Category category = categoryService.findById(categoryId);

product.getCategories().add(category);
productService.save(product);
```

> 5. Para consultar os produtos de uma determinada categoria:

```java
Category category = categoryService.findById(categoryId);
List<Product> products = category.getProducts();
```

> Essas são as etapas básicas para configurar uma associação muitos-para-muitos entre entidades no JPA. Lembre-se de ajustar o exemplo de acordo com o seu domínio e as necessidades específicas da sua aplicação.

# 
# 
* # Classes da camada "Comtrolador REST"