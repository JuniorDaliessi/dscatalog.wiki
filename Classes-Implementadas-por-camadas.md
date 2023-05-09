# Comtrolador REST 

## Classe CategoryResources

> A classe `CategoryResources` é um Rest Controller que implementa as rotas REST para manipulação de dados referentes às categorias de um aplicativo. Ela utiliza a biblioteca Spring Framework para gerenciamento de requisições HTTP.

### Atributos

> A classe possui apenas um atributo:

> - `service`: é uma instância da classe `CategoryService` injetada automaticamente pelo Spring Framework através da anotação `@Autowired`. Essa classe é responsável por acessar os dados de categoria no banco de dados e realizar operações de CRUD (create, read, update, delete).

### Métodos

> A classe possui três métodos públicos:

> - `findAll()`: esse método responde a uma requisição do tipo GET para a rota `/categories`. Ele utiliza a anotação `@GetMapping` para indicar que responde a esse tipo de requisição. Esse método chama o método `findAll()` da classe `CategoryService` para obter uma lista de objetos `CategoryDTO`. Em seguida, retorna um objeto `ResponseEntity` contendo a lista de objetos `CategoryDTO` no corpo da resposta.
> - `findById(Long id)`: esse método responde a uma requisição do tipo GET para a rota `/categories/{id}`, onde `{id}` é um parâmetro da rota que representa o id da categoria. Ele utiliza a anotação `@GetMapping` para indicar que responde a esse tipo de requisição e recebe o parâmetro `id` com a anotação `@PathVariable`. Esse método chama o método `findById(Long id)` da classe `CategoryService`, passando o parâmetro `id`. Em seguida, retorna um objeto `ResponseEntity` contendo o objeto `CategoryDTO` no corpo da resposta.
> - `insert(CategoryDTO dto)`: esse método responde a uma requisição do tipo POST para a rota `/categories`. Ele utiliza a anotação `@PostMapping` para indicar que responde a esse tipo de requisição e recebe um objeto `CategoryDTO` no corpo da requisição com a anotação `@RequestBody`. Esse método chama o método `insert(CategoryDTO dto)` da classe `CategoryService`, passando o objeto `CategoryDTO`. Em seguida, retorna um objeto `ResponseEntity` contendo o objeto `CategoryDTO` inserido no corpo da resposta e um header `Location` com a URL para acessar o objeto inserido.

### Anotações

> A classe utiliza três anotações do Spring Framework:

> - `@RestController`: essa anotação indica que a classe é um Rest Controller, ou seja, um controlador de rotas REST.
> - `@RequestMapping(value = "/categories")`: essa anotação indica o caminho da rota principal do recurso, que é `/categories`.
> - `@Autowired`: essa anotação é utilizada para injetar a dependência da classe `CategoryService`.

> Além dessas anotações, cada método utiliza a anotação `@GetMapping` ou `@PostMapping` para indicar que responde a uma requisição do tipo GET ou POST.

### Retorno

> Os métodos `findAll()` e `findById(Long id)` da classe retornam objetos `ResponseEntity` com o status HTTP 200 (ok) e o corpo da resposta contendo a lista de objetos `CategoryDTO` ou o objeto `CategoryDTO` correspondente ao id fornecido. O método `insert(CategoryDTO dto)` retorna um objeto `ResponseEntity` com o status HTTP 201 (created) e o objeto `CategoryDTO` inserido no corpo

### Dependências

> A classe `CategoryResources` depende da classe `CategoryService`, que é injetada automaticamente pelo Spring Framework através da anotação `@Autowired`.

### Conclusão

> A classe `CategoryResources` é uma implementação de um Rest Controller para manipulação de dados de categoria de um aplicativo utilizando a biblioteca Spring Framework. Ela possui métodos para obter a lista de todas as categorias e obter uma categoria específica pelo seu id. A classe depende da classe `CategoryService` para realizar as operações de CRUD no banco de dados.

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