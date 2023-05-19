* ## Category

> A classe `Category` representa a entidade Category no banco de dados. Ela possui atributos que representam as colunas da tabela `tb_category` e métodos para acessar e manipular esses atributos. A classe utiliza as anotações do `Jakarta Persistence` para mapear a classe como uma entidade e as colunas como atributos. A classe possui um construtor padrão e um construtor com argumentos para facilitar a criação de objetos. Além disso, a classe possui métodos getters e setters para acessar e modificar os atributos, e métodos com as anotações `@PrePersist` e `@PreUpdate` para definir a data de criação e atualização da categoria.

### Atributos

> * `id`: identificador único da categoria.
> * `name`: nome da categoria.
> * `createdAt`: data de criação da categoria.
> * `updatedAt`: data de atualização da categoria.

### Métodos:

> * `getId()`: retorna o identificador único da categoria.
> * `setId(Long id)`: define o identificador único da categoria.
> * `getName()`: retorna o nome da categoria.
> * `setName(String name)`: define o nome da categoria.
> * `getCreatedAt()`: retorna a data de criação da categoria.
> * `prePersist()`: método executado antes de persistir os dados no banco de dados para definir a data de criação da categoria.
> * `getUpdatedAt()`: retorna a data de atualização da categoria.
> * `preUpdate()`: método executado antes de atualizar os dados no banco de dados para definir a data de atualização da categoria.

### Anotações do Jakarta Persistence:

> * `@Entity`: indica que a classe é uma entidade.
> * `@Table(name = "tb_category")`: indica que a classe é uma tabela com o nome "tb_category".
> * `@Id`: indica que o atributo é uma chave primária.
> * `@GeneratedValue(strategy = GenerationType.IDENTITY)`: indica que o atributo é auto incrementado.
> * `@Column(columnDefinition = "TIMESTAMP WITHOUT TIME ZONE")`: indica que o atributo é uma coluna do banco de dados.

### Dependências
* A classe `Category` não possui dependências externas.

### Conclusão

> A classe `Category` representa uma entidade de categoria no banco de dados. Ela possui os atributos id, name, createdAt e updatedAt, e métodos para acessar e definir esses atributos. A classe utiliza anotações do `Jakarta Persistence` para indicar que é uma entidade, uma tabela, uma chave primária e colunas do banco de dados.```

# Comtrolador REST 

* ## Classe CategoryResources

> A classe `CategoryResources` é um Rest Controller que implementa as rotas REST para manipulação de dados referentes às categorias de um aplicativo. Ela utiliza a biblioteca Spring Framework para gerenciamento de requisições HTTP.

### Atributos

> A classe possui apenas um atributo:

> - `service`: é uma instância da classe `CategoryService` injetada automaticamente pelo Spring Framework através da anotação `@Autowired`. Essa classe é responsável por acessar os dados de categoria no banco de dados e realizar operações de CRUD (create, read, update, delete).

### Métodos

> A classe possui quatro métodos públicos:

> - `findAll()`: esse método responde a uma requisição do tipo GET para a rota `/categories`. Ele utiliza a anotação `@GetMapping` para indicar que responde a esse tipo de requisição. Esse método chama o método `findAll()` da classe `CategoryService` para obter uma lista de objetos `CategoryDTO`. Em seguida, retorna um objeto `ResponseEntity` contendo a lista de objetos `CategoryDTO` no corpo da resposta.
> - `findById(Long id)`: esse método responde a uma requisição do tipo GET para a rota `/categories/{id}`, onde `{id}` é um parâmetro da rota que representa o id da categoria. Ele utiliza a anotação `@GetMapping` para indicar que responde a esse tipo de requisição e recebe o parâmetro `id` com a anotação `@PathVariable`. Esse método chama o método `findById(Long id)` da classe `CategoryService`, passando o parâmetro `id`. Em seguida, retorna um objeto `ResponseEntity` contendo o objeto `CategoryDTO` no corpo da resposta.
> - `insert(CategoryDTO dto)`: esse método responde a uma requisição do tipo POST para a rota `/categories`. Ele utiliza a anotação `@PostMapping` para indicar que responde a esse tipo de requisição e recebe um objeto `CategoryDTO` no corpo da requisição com a anotação `@RequestBody`. Esse método chama o método `insert(CategoryDTO dto)` da classe `CategoryService`, passando o objeto `CategoryDTO`. Em seguida, retorna um objeto `ResponseEntity` contendo o objeto `CategoryDTO` inserido no corpo da resposta e um header `Location` com a URL para acessar o objeto inserido.
> - `update(@PathVariable Long id, @RequestBody CategoryDTO dto)`: esse método responde a uma requisição do tipo PUT para a rota `/categories/{id}`, onde `{id}` é um parâmetro da rota que representa o id da categoria. Ele utiliza a anotação `@PutMapping` para indicar que responde a esse tipo de requisição e recebe o parâmetro `id` com a anotação `@PathVariable` e o objeto `CategoryDTO` no corpo da requisição com a anotação `@RequestBody`. Esse método chama o método `update(Long id, CategoryDTO dto)` da classe `CategoryService`, passando o parâmetro `id` e o objeto `CategoryDTO`. Em seguida, retorna um objeto `ResponseEntity` contendo o objeto `CategoryDTO` atualizado no corpo da resposta.id e o objeto CategoryDTO. Em seguida, retorna um objeto ResponseEntity contendo o objeto CategoryDTO atualizado no corpo da resposta.
> - `delete(@PathVariable Long id)`: esse método responde a uma requisição do tipo DELETE para a rota `/categories/{id}`, onde `{id}` é um parâmetro da rota que representa o id da categoria. Ele utiliza a anotação `@DeleteMapping` para indicar que responde a esse tipo de requisição e recebe o parâmetro id com a anotação `@PathVariable`. Esse método chama o método `delete(Long id)` da classe `CategoryService`, passando o parâmetro id. Em seguida, retorna um objeto `ResponseEntity` com o status HTTP 204 (no content) e sem corpo da resposta.

### Anotações

> A classe utiliza cinco anotações do Spring Framework:

> * `@RestController`: essa anotação indica que a classe é um Rest Controller, ou seja, um controlador de rotas REST.
> * `@RequestMapping(value = "/categories")`: essa anotação indica o caminho da rota principal do recurso, que é `/categories`.
> * `@Autowired`: essa anotação é utilizada para injetar a dependência da classe `CategoryService`.
> * `@GetMapping`, `@PostMapping`, `@PutMapping` e `@DeleteMapping`: essas anotações são utilizadas para indicar que os métodos respondem a requisições do tipo GET, POST, PUT e DELETE, respectivamente.

### Retorno

> Os métodos `findAll()` e `findById(Long id)` da classe retornam objetos `ResponseEntity` com o status HTTP 200 (ok) e o corpo da resposta contendo a lista de objetos `CategoryDTO` ou o objeto `CategoryDTO` correspondente ao id fornecido. O método `insert(CategoryDTO dto)` retorna um objeto `ResponseEntity` com o status HTTP 201 (created) e o objeto `CategoryDTO` inserido no corpo da resposta e um header Location com a URL para acessar o objeto inserido. O método `update(@PathVariable Long id, @RequestBody CategoryDTO dto)` retorna um objeto `ResponseEntity` com o status HTTP 200 (ok) e o objeto `CategoryDTO` atualizado no corpo da resposta. O método `delete(@PathVariable Long id)` retorna um objeto `ResponseEntity` com o status HTTP 204 (no content) e sem corpo da resposta.

### Dependências

> A classe `CategoryResources` depende da classe `CategoryService`, que é injetada automaticamente pelo Spring Framework através da anotação `@Autowired`.

### Conclusão

> A classe `CategoryResources` é uma implementação de um Rest Controller para manipulação de dados de categoria de um aplicativo utilizando a biblioteca Spring Framework. Ela possui métodos para obter a lista de todas as categorias, obter uma categoria específica pelo seu id, inserir, atualizar e deletar categorias. A classe depende da classe `CategoryService` para realizar as operações de CRUD no banco de dados.

> Exemplo de uso:
Ao acessar o endpoint "/categories" através de um navegador ou de uma requisição HTTP, será retornado um 
JSON contendo uma lista com todas as categorias cadastradas no sistema.

> A classe `CategoryResources` é um controlador REST que  disponibiliza endpoints para operações CRUD (Create, Read, Update e  Delete) de uma entidade de categoria. Aqui estão alguns exemplos de como essa classe pode ser usada:



> 1. Para recuperar todas as categorias:

```json
bash
GET http://localhost:8080/categories

Response:
[
  {
      "id": 1,
      "name": "Eletrônicos"
  },
  {
      "id": 2,
      "name": "Livros"
  },
  {
      "id": 3,
      "name": "Roupas"
  }
]
```

> 1. Para recuperar uma categoria específica pelo seu ID:

```json
bash
GET http://localhost:8080/categories/1

Response:
{
  "id": 1,
  "name": "Eletrônicos"
}
```

> 1. Para criar uma nova categoria:

```json
bash
POST http://localhost:8080/categories

Request:
{
  "name": "Brinquedos"
}

Response:
{
  "id": 4,
  "name": "Brinquedos"
}
```

> 1. Para atualizar uma categoria existente:

```json
bash
PUT http://localhost:8080/categories/4

Request:
{
  "name": "Jogos"
}

Response:
{
  "id": 4,
  "name": "Jogos"
}
```

> 1. Para excluir uma categoria existente:

```json
bash
DELETE http://localhost:8080/categories/4

Response: 204 No Content
```

> Esses são apenas alguns exemplos de como a classe `CategoryResources` pode ser usada. Os endpoints e as respostas podem variar de acordo com as necessidades do projeto.

* ## **Classe ResourceExceptionHandler**

> A classe `ResourceExceptionHandler` é um tratador de exceções que intercepta erros lançados durante o processamento de uma requisição e retorna uma resposta HTTP personalizada.

### Atributos

> A classe não possui atributos.

### Métodos

> A classe possui dois métodos público:

> - `entityNotFound(ResourceNotFoundException` e, `HttpServletRequest request)`: esse método é responsável por tratar exceções do tipo `ResourceNotFoundException`, que é lançada quando um recurso não é encontrado no banco de dados. Ele recebe como parâmetro a exceção lançada e o objeto `HttpServletRequest` que contém informações sobre a requisição que causou o erro. Em seguida, cria um objeto `StandardError`, preenchendo-o com informações sobre o erro, como data e hora, status HTTP, mensagem de erro e caminho da requisição. Por fim, retorna um objeto `ResponseEntity` contendo o objeto `StandardError` no corpo da resposta e o status HTTP 404 (not found).
> - `database(DatabaseExeption` e, `HttpServletRequest request)`: esse método é responsável por tratar exceções do tipo `DatabaseExeption`, que é lançada quando ocorre um erro no banco de dados. Ele recebe como parâmetro a exceção lançada e o objeto `HttpServletRequest` que contém informações sobre a requisição que causou o erro. Em seguida, cria um objeto `StandardError`, preenchendo-o com informações sobre o erro, como data e hora, status HTTP, mensagem de erro e caminho da requisição. Por fim, retorna um objeto `ResponseEntity` contendo o objeto `StandardError` no corpo da resposta e o status HTTP 400 (bad request).

### Anotações

> A classe utiliza a anotação `@ControllerAdvice`, que indica que ela é um tratador de exceções para todas as classes controladoras do aplicativo.

> O método `entityNotFound` utiliza a anotação `@ExceptionHandler(ResourceNotFoundException.class)`, que indica que ele é um tratador de exceções específico para o tipo `ResourceNotFoundException`.

> O método database utiliza a anotação `@ExceptionHandler(DatabaseExeption.class)`, que indica que ele é um tratador de exceções específico para o tipo `DatabaseExeption`.

### Retorno

> Os métodos `entityNotFound` e database retornam um objeto `ResponseEntity` com o status HTTP e o corpo da resposta contendo um objeto `StandardError` com informações sobre o erro.

### Dependências

> A classe depende das classes `ResourceNotFoundException` e `DatabaseExeption` da `package com.devsuperior.backend.services.exceptions` para tratar exceções do tipo `ResourceNotFoundException` e `DatabaseExeption`, respectivamente.

* ## **Classe StandardError**

> A classe `StandardError` é uma classe auxiliar para lidar com exceções nas rotas REST do aplicativo. Ela é utilizada como corpo de resposta quando ocorrem erros nas requisições.

### Atributos

> A classe possui os seguintes atributos:

> - `timestamp`: é um objeto da classe `Instant` que representa o momento em que o erro ocorreu.
> - `status`: é um número inteiro que representa o status HTTP da resposta. Por exemplo, 404 indica que o recurso não foi encontrado e 500 indica um erro interno no servidor.
> - `error`: é uma string que representa o tipo de erro que ocorreu. Por exemplo, "Not Found" indica que o recurso não foi encontrado.
> - `message`: é uma string que representa uma mensagem mais detalhada sobre o erro que ocorreu.
> - `path`: é uma string que representa o caminho da rota que causou o erro.

### Métodos

> A classe possui os seguintes métodos:

> - `getTimestamp()`: retorna o objeto `Instant` que representa o momento em que o erro ocorreu.
> - `setTimestamp(Instant timestamp)`: define o objeto `Instant` que representa o momento em que o erro ocorreu.
> - `getStatus()`: retorna o número inteiro que representa o status HTTP da resposta.
> - `setStatus(Integer status)`: define o número inteiro que representa o status HTTP da resposta.
> - `getError()`: retorna a string que representa o tipo de erro que ocorreu.
> - `setError(String error)`: define a string que representa o tipo de erro que ocorreu.
> - `getMessage()`: retorna a string que representa uma mensagem mais detalhada sobre o erro que ocorreu.
> - `setMessage(String message)`: define a string que representa uma mensagem mais detalhada sobre o erro que ocorreu.
> - `getPath()`: retorna a string que representa o caminho da rota que causou o erro.
> - `setPath(String path)`: define a string que representa o caminho da rota que causou o erro.

### Construtor

> A classe possui um construtor padrão vazio, que não recebe nenhum argumento.

### Utilização

> A classe é utilizada para encapsular informações sobre erros que ocorrem nas rotas REST do aplicativo. Quando um erro ocorre, um objeto `StandardError` é criado com as informações relevantes sobre o erro e é enviado como resposta ao cliente.

### Exemplo de Uso

> Suponha que um cliente faça uma requisição para a rota `/products` com um ID de categoria inválido. O servidor pode responder com um objeto `StandardError` que contém informações sobre o erro, como o seguinte:

 

 ```java
 json
 {
   "timestamp": "2023-05-03T18:29:36.210Z",
   "status": 404,
   "error": "Not Found",
   "message": "Category not found",
   "path": "/products?categoryId=9999"
 }
 ```

GitHub Copilot: Abaixo está a documentação atualizada para a classe `CategoryService`:

# **Camada de serviço**

* ## **Classe `CategoryService`**

> A classe `CategoryService` é responsável por implementar a lógica de negócio para a manipulação de dados de categoria de um aplicativo. Ela utiliza a biblioteca Spring Framework para acesso ao banco de dados.

### Atributos

> A classe possui um atributo:

> - `repository`: é uma instância da classe `CategoryRepository` injetada automaticamente pelo Spring Framework através da anotação `@Autowired`. Essa classe é responsável por realizar as operações de CRUD (create, read, update, delete) no banco de dados para a entidade `Category`.

### Métodos

> A classe possui quatro métodos públicos:

> - `findAll()`: esse método retorna uma lista de objetos `CategoryDTO` com todas as categorias cadastradas no banco de dados. Ele utiliza a anotação `@Transactional(readOnly = true)` para indicar que a operação é somente leitura. Esse método chama o método `findAll()` da classe `CategoryRepository` para obter uma lista de objetos `Category`. Em seguida, usa uma expressão lambda para converter cada objeto `Category` em um objeto `CategoryDTO`. Por fim, retorna a lista de objetos `CategoryDTO`.
> - `findById(Long id)`: esse método retorna um objeto `CategoryDTO` correspondente ao id fornecido. Ele utiliza a anotação `@Transactional(readOnly = true)` para indicar que a operação é somente leitura. Esse método chama o método `findById(Long id)` da classe `CategoryRepository`, passando o parâmetro `id`. Em seguida, usa a classe `Optional` para verificar se o objeto `Category` foi encontrado no banco de dados. Se não foi encontrado, lança uma exceção `ResourceNotFoundException`. Caso contrário, converte o objeto `Category` em um objeto `CategoryDTO` e retorna o objeto `CategoryDTO`.
> - `insert(CategoryDTO dto)`: esse método cria uma nova categoria no banco de dados. Ele instancia um novo objeto `Category`, define o nome da categoria e salva no banco de dados usando o método `save()` da classe `CategoryRepository`. Em seguida, converte o objeto `Category` em um objeto `CategoryDTO` e retorna o objeto `CategoryDTO`.
> - `update(Long id, CategoryDTO dto)`: esse método atualiza uma categoria existente no banco de dados. Ele utiliza a anotação `@Transactional` para indicar que a operação é transacional. O método chama o método `getReferenceById(Long id)` da classe `CategoryRepository` para obter uma referência ao objeto `Category` a ser atualizado. Em seguida, define o nome da categoria com o valor do atributo `name` do objeto `CategoryDTO` passado como parâmetro e salva no banco de dados usando o método `save()` da classe `CategoryRepository`. Por fim, converte o objeto `Category` em um objeto `CategoryDTO` e retorna o objeto `CategoryDTO`.
> - `delete(Long id)`: esse método deleta uma categoria do banco de dados. Ele não utiliza a anotação `@Transactional`, pois a operação de exclusão não precisa ser transacional. O método recebe o parâmetro id que representa o id da categoria a ser deletada e chama o método `delete(Long id)` da classe `CategoryRepository`, passando o parâmetro id. O método chama o método `delete(Long id)` da classe `CategoryRepository`, passando o parâmetro id.

### Anotações

> A classe utiliza a anotação `@Service` do Spring Framework para indicar que a classe é um componente do Spring que será injetado automaticamente em outras classes que dependem dela.

> Os métodos da classe utilizam a anotação `@Transactional(readOnly = true)` ou `@Transactiona`l para indicar que a operação é somente leitura ou transacional no banco de dados.

> A classe depende da classe `CategoryRepository`, que é injetada automaticamente pelo Spring Framework através da anotação `@Autowired`.

### Retorno

> Os métodos `findAll()`, `findById(Long id)`, `insert(CategoryDTO dto)`, `update(Long id, CategoryDTO dto)` e `delete(Long id)` da classe retornam objetos `CategoryDTO`.

### Exceções

> A classe lança a exceção `ResourceNotFoundException` quando uma categoria não é encontrada no banco de dados.

### Conclusão

> A classe `CategoryService` é responsável por implementar a lógica de negócio para a manipulação de dados de categoria de um aplicativo utilizando a biblioteca Spring Framework. Ela possui métodos para obter a lista de todas as categorias, obter uma categoria específica pelo seu id, criar uma nova categoria, atualizar uma categoria existente e deletar uma categoria. A classe depende da classe `CategoryRepository` para realizar as operações de CRUD no banco de dados. Os métodos `findAll()`, `findById(Long id)`, `insert(CategoryDTO dto)`, `update(Long id`, `CategoryDTO dto)` e `delete(Long id)` da classe retornam objetos `CategoryDTO`.

### Exemplo de uso

> Ao utilizar a classe `CategoryService`, é possível obter uma lista com todas as categorias cadastradas no sistema através do método `findAll()`. Para isso, basta injetar a instância de `CategoryService` em outras classes e chamar o método desejado. Por exemplo:



```java
@Autowired
private CategoryService categoryService;

@GetMapping
public ResponseEntity<List<CategoryDTO>> findAll() {
    List<CategoryDTO> list = categoryService.findAll();
    return ResponseEntity.ok().body(list);
}

@GetMapping(value = "/{id}")
public ResponseEntity<CategoryDTO> findById(@PathVariable Long id) {
    CategoryDTO dto = categoryService.findById(id);
    return ResponseEntity.ok().body(dto);
}

@PostMapping
public ResponseEntity<CategoryDTO> insert(@RequestBody CategoryDTO dto) {
    dto = categoryService.insert(dto);
    URI uri = ServletUriComponentsBuilder.fromCurrentRequest().path("/{id}").buildAndExpand(dto.getId()).toUri();
    return ResponseEntity.created(uri).body(dto);
}

@PutMapping(value = "/{id}")
public ResponseEntity<CategoryDTO> update(@PathVariable Long id, @RequestBody CategoryDTO dto) {
    dto = categoryService.update(id, dto);
    return ResponseEntity.ok().body(dto);
}

@DeleteMapping(value = "/{id}")
public ResponseEntity<Void> delete(@PathVariable Long id) {
    categoryService.delete(id);
    return ResponseEntity.noContent().build();
}
```
 

## **Classe ResourceNotFoundException**

> A classe `ResourceNotFoundException` é uma exceção personalizada que pode ser lançada por um serviço quando um recurso solicitado não é encontrado.

### Construtor

> A classe possui um único construtor que recebe uma mensagem de erro como parâmetro:

> - `ResourceNotFoundException(String msg)`: cria uma nova exceção com a mensagem de erro especificada.

### Herança

> A classe herda da classe `RuntimeException`, que é uma classe de exceção não verificada. Isso significa que o compilador não obriga a lidar com essa exceção (através de uma cláusula try-catch, por exemplo), tornando a classe uma opção conveniente para lançar exceções em serviços.

## Conclusão

> A classe `ResourceNotFoundException` é uma exceção personalizada que pode ser lançada por um serviço quando um recurso solicitado não é encontrado. Isso permite que o serviço notifique o cliente (ou a camada de controle) de que algo deu errado de forma clara e precisa.

## **Classe `DatabaseExeption`**

> A classe `DatabaseExeption` é uma exceção personalizada que pode ser lançada por um serviço quando ocorre um erro no banco de dados.

### Construtor

> A classe possui um único construtor que recebe uma mensagem de erro como parâmetro:
> * `DatabaseExeption(String msg)`: cria uma nova exceção com a mensagem de erro especificada.

### Herança

> A classe herda da classe `RuntimeException`, que é uma classe de exceção não verificada. Isso significa que o compilador não obriga a lidar com essa exceção (através de uma cláusula `try-catch`, por exemplo), tornando a classe uma opção conveniente para lançar exceções em serviços.

### Conclusão

> A classe `DatabaseExeption` é uma exceção personalizada que pode ser lançada por um serviço quando ocorre um erro no banco de dados. Isso permite que o serviço notifique o cliente (ou a camada de controle) de que algo deu errado de forma clara e precisa.

# **Camada de acesso a dados (Repository)**

## **Classe `CategoryRepository`**

> A classe `CategoryRepository` é responsável por fornecer o acesso aos dados das categorias no banco de dados. Ela utiliza a biblioteca Spring Data JPA para realizar operações de persistência.

### Anotações

> A classe utiliza a seguinte anotação do Spring Framework:

> - `@Repository`: essa anotação indica que a classe é um componente do Spring que será injetado automaticamente em outras classes que dependem dela.

### Herança

> A classe estende a interface `JpaRepository<Category, Long>`. Essa interface faz parte do Spring Data JPA e fornece métodos prontos para realizar operações de CRUD (create, read, update, delete) no banco de dados para a entidade `Category`. A interface `JpaRepository` é parametrizada com dois tipos: o tipo da entidade (`Category`) e o tipo do identificador da entidade (`Long`).

### Métodos

> A classe `CategoryRepository` herda os métodos da interface `JpaRepository` e também pode definir métodos personalizados, se necessário. Alguns dos métodos fornecidos pela interface `JpaRepository` incluem:

> - `findAll()`: retorna todas as categorias no banco de dados.
> - `findById(Long id)`: retorna a categoria com o ID fornecido.
> - `save(Category category)`: salva a categoria no banco de dados.
> - `delete(Category category)`: exclui a categoria do banco de dados.

> Esses métodos são implementados automaticamente pelo Spring Data JPA, com base nas convenções de nomenclatura e nas anotações presentes na entidade `Category`.

### Conclusão

> A classe `CategoryRepository` é responsável por fornecer o acesso aos dados das categorias no banco de dados. Ela estende a interface `JpaRepository` do Spring Data JPA e fornece métodos para realizar operações de CRUD no banco de dados. Através dessa classe, é possível obter, salvar, atualizar e excluir categorias do banco de dados de forma simples e eficiente.

Exemplo de uso:
> Ao utilizar a classe `CategoryRepository`, é possível realizar consultas e operações de persistência relacionadas às categorias no banco de dados. Por exemplo, para obter todas as categorias cadastradas no sistema, basta injetar a instância de `CategoryRepository` em outras classes e chamar o método `findAll()`.




