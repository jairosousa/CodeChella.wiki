# Testes com Webflux

Este capítulo aborda estratégias e ferramentas para testar aplicações desenvolvidas com Spring Webflux. Os principais tópicos incluem:

## 1. Testes Unitários

Utilize o `@WebFluxTest` para testar controladores isoladamente, simulando requisições HTTP e verificando respostas.

```java
@WebFluxTest(MyController.class)
public class MyControllerTest {
      @Autowired
      private WebTestClient webTestClient;

      @Test
      public void testGetEndpoint() {
            webTestClient.get().uri("/endpoint")
                  .exchange()
                  .expectStatus().isOk()
                  .expectBody()
                  .jsonPath("$.field").isEqualTo("value");
      }
}
```

## 2. Testes de Integração

Para testar o fluxo completo, utilize o contexto da aplicação com dependências reais ou mockadas.

```java
@SpringBootTest
@AutoConfigureWebTestClient
public class IntegrationTest {
      @Autowired
      private WebTestClient webTestClient;

      // Testes de integração aqui
}
```

## 3. Testando Fluxos Reativos

Use o `StepVerifier` para validar Publishers (`Mono`, `Flux`):

```java
@Test
public void testFlux() {
      Flux<String> flux = Flux.just("a", "b", "c");
      StepVerifier.create(flux)
            .expectNext("a", "b", "c")
            .verifyComplete();
}
```

## 4. Dicas

- Prefira WebTestClient para endpoints reativos.
- MockBean pode ser usado para simular dependências.
- Teste cenários de erro e concorrência.




