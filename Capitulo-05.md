# Testes com Webflux
Estamos chegando à reta final da nossa implementação. Criamos uma API reativa para trabalhar com o nosso projeto CodeChella, um site de venda de ingressos para eventos diversos.

Devido ao esgotamento de alguns ingressos em tempo real e à necessidade de informar a posição na fila para os usuários, foi necessário utilizar uma API reativa. Esse cenário foi mais adequado para o uso desse tipo de tecnologia, e aproveitamos o recurso do Spring WebFlux para isso.

Além disso, utilizamos o SSE, que é o *Server-Sent Events*, e fizemos uma conexão com uma API externa de forma assíncrona e não bloqueante, usando o **WebClient**.

Antes de concluir o nosso projeto, é essencial implementar testes. Vamos criar o recurso de testar o nosso controlador de eventos de forma reativa. Para isso, utilizaremos o banco de dados em memória, o **H2**.

> ### ℹ️ Quando estamos realizando testes, não queremos comprometer a integridade do nosso banco de dados.

Portanto, vamos subir um banco em memória, rodar as migrations e realizar testes de inserção, exclusão e outras operações sobre os eventos.

## Criando as configurações
Nosso primeiro procedimento será incluir as dependências do **H2** no arquivo `pom.xml`. Dentro do arquivo "pom.xml", ao final da última dependência, que é a dependência do io.projectreactor, incluiremos as dependências do H2.

```xml
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>io.r2dbc</groupId>
            <artifactId>r2dbc-h2</artifactId>
            <scope>runtime</scope>
        </dependency>
```

As dependências são o `h2database` e o `io.r2dbc`, pois estamos trabalhando com um projeto reativo. Usaremos sempre o R2DBC, que é o *Reactive Relational Database Connectivity*. Após incluir as dependências, clicaremos no ícone do Maven para carregar as modificações e baixar as dependências necessárias.

Como não estamos usando nosso próprio banco de dados, precisamos indicar a URL desse banco. Dentro da parte de testes em "src > main > test", criaremos uma pasta "Resources" e um arquivo `application.yml` para configurar a URL de conexão ao H2.

No Explorador de arquivos, clicaremos com o botão direito do mouse sobre a pasta "test" e selecionaremos a opção "New > Directory". Chamaremos a nova pasta de "resources" e, dentro dela, criaremos um novo arquivo clicando com o botão direito do mouse sobre ela e selecionando "New > File". Chamaremos esse arquivo de "application.properties"

Dentro de "`application.yml`", configuraremos a URL do H2 usando a propriedade `spring.r2dbc.url`. Como estamos usando o H2, a URL será `r2dbc:h2:mem:///test`. As três barras (`///`) são usadas porque estamos trabalhando com o projeto reativo e test seria o nome do banco de dados.

Incluiremos a opção `CASE_INSENSITIVE_IDENTIFIERS=TRUE` para evitar problemas com identificadores em letras maiúsculas ou minúsculas. Também adicionaremos o parâmetro `DB_CLOSE_DELAY=-1` para que a conexão do banco não seja fechada após o primeiro teste.

Se não inserirmos esse parâmetro, assim que o banco é iniciado, ele fecha. Não queremos que a conexão seja fechada.

```yml
spring:
  r2dbc:
    url: r2dbc:h2:mem:///test;CASE_INSENSITIVE_IDENTIFIERS=TRUE
```
Precisamos informar a URL do Flyway para que ele consiga executar e localizar as migrations. Para isso, usaremos `spring.flyway.url` com a mesma URL do R2DBC, mas trocando para `jdbc` e retirando as três barras.

```yml
spring:
  flyway:
    url: jdbc:h2:mem:test;CASE_INSENSITIVE_IDENTIFIERS=TRUE
```

Indicaremos a localização das migrations com spring.`flyway.locations=filesystem:src/main/resources/db/migration`.

Com essas configurações, o banco H2 deve subir, criar a tabela de eventos e inserir alguns dados.

## Programando o teste
Agora, programaremos o nosso teste. Dentro de "src > test > java", no pacote "br.com.jnsdev.codechella > ApplicationTests", implementaremos o nosso teste.

Configuraremos o ambiente web ao lado da anotação `@SpringBootTest`, pedindo para que a aplicação suba em uma porta aleatória com `webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT`.

Usamos a `RANDOM_PORT` porque a porta, nesse caso, é indiferente. O que nos interessa é que a aplicação esteja rodando e possamos fazer os testes no controlador, inserindo e buscando eventos por ID, fazendo traduções etc.

Para construir testes numa API reativa, usaremos o Web Test Client, que o WebFlux fornece. Faremos um `@Autowired` para injetar o `WebTestClient`, dentro da classe `ApplicationTests`.

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class ApplicationTests {

    @Autowired
    private WebTestClient webTestClient;
```

Criamos o nosso primeiro teste, que veio por padrão sem nada:

```java
@Test
void contextLoads() {
}
```

Vamos renomear o método `contextLoads()` para `cadastraNovoEvento()`. Dentro desse teste, criaremos um `EventoDto` que chamaremos de `dto` e faremos um `new EventoDto()` passando os atributos. Passaremos o id `null` porque queremos que ele o gere automaticamente. Em seguida, o `TipoEvento` será do tipo `SHOW`, o nome do evento será `"Kiss"`.

Para a data, escreveremos `LocalDate.parse()` com a data `"2025-01-01"`. Já a descreição do evento será `"Show da melhor banda que existe"`.


```java
    @Test
    void cadastraNovoEvento() {
        EventoDto dto = new EventoDto(null, TipoEvento.SHOW, "Kiss",
                LocalDate.parse("2025-01-01"), "Show da melhor banda que existe");
```

Para testar o cadastro desse evento no banco H2, usaremos o `webTestClient.post()`, ou seja, uma requisição POST para a URI `"/eventos"`, pois ele rodará em uma porta qualquer, mas depois dela, a rota será `"/eventos"`.

O `bodyValue` será o `dto` criado, pois é lá que estão os dados do evento que queremos cadastrar. Após indicar o `body`, acrescentaremos `.exchange(),` para enviar a requisição. Depois disso, verificaremos o status esperado com `expectStatus().isCreated()`, já que toda vez que enviamos uma requisição `POST`, teoricamente, ele deve devolver um código "`201 Created`".

Em seguida, pediremos para verificar o corpo da resposta com `expectBody(EventoDto.class).value()`, indicando o tipo de estrutura que deve ser devolvida com `EventoDto.class`. Dentro dos parênteses de .`value()`, escreveremos `response -> {}` e conferiremos o que está vindo dentro da resposta.

Dentro das chaves, começaremos a fazer os `assert`. A primeira coisa que queremos verificar é se o ID foi criado. Por isso, verificaremos se o ID não é nulo com `assertNotNull(response.id())`.

Importaremos a classe `assertNotNull` clicando sobre ela com o botão direito do mouse e escolhendo a opção *"Import static method 'org.junit.jupiter.api.Assertions.assertNotNull()'"*.

Faremos as outras verificações como a do tipo do evento com `assertEquals()`. Vamos importar o `assertEquals()`, passando primeiro como parâmetro o que foi criado e, em seguida, o que esperamos: `dto.tipo()`, `response.tipo()`. Repetiremos esse processo para os outros campos: `nome`, `data` e `descricao`.

```java
        webTestClient.post().uri("/eventos").bodyValue(dto)
                .exchange()
                .expectStatus().isCreated()
                .expectBody(EventoDto.class)
                .value(response -> {
                    assertNotNull(response.id());
                    assertEquals(dto.tipo(), response.tipo());
                    assertEquals(dto.nome(), response.nome());
                    assertEquals(dto.data(), response.data());
                    assertEquals(dto.descricao(), response.descricao());
                });
```

## Executando o teste e corrigindo os erros
Executaremos o teste clicando na seta verde ao lado esquerdo do método `cadastraNovoEvento`. Obtivemos um erro. Em vez de `201 CREATED`, foi enviado um `500 INTERNAL_SERVER_ERROR`. Esse erro aconteceu porque a tabela **"EVENTOS"** não foi encontrada.

Corrigiremos esse erro voltando ao arquivo "`application.yml`" e incluindo `DB_CLOSE_DELAY=-1` também no flyway, da seguinte forma:

```yml
spring:
  flyway:
    url: jdbc:h2:mem:test;CASE_INSENSITIVE_IDENTIFIERS=TRUE;DB_CLOSE_DELAY=-1
```

Após essa modificação, executaremos o teste novamente. Tivemos um novo erro. Esperávamos o `201 CREATED`, mas recebemos `200 OK`. Abriremos o arquivo "`EventoController`" e observaremos que não especificamos que ele deveria devolver um status 201 em `cadastrar()`.

Esse é um dos princípios do TDD (Test-Driven Development): orientamos a implementação ao teste. Não fizemos isso, mas só o fato de testarmos antes de liberar para a implementação possibilitou que identificássemos um erro. Logo abaixo de `@PostMapping`, vamos escrever: `@ResponseStatus(HttpStatus.CREATED)`.

Vamos executar o teste mais uma vez, voltando ao arquivo "CodeChellaApplicationTests" e executaremos o `cadastraNovoEvento()` clicando na seta verde do lado esquerdo dessa linha de código.

Após corrigir o controlador, executaremos novamente o teste para verificar se ele passa. O teste passou, indicando que o banco H2 foi corretamente configurado, a tabela de eventos foi criada e os dados foram inseridos conforme esperado.
![image-test-01](img/image-test-01.png)

> ℹ️ Testes são fundamentais para garantir a qualidade da aplicação e identificar possíveis erros antes de liberar para produção.