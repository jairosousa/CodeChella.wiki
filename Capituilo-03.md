# Gerando stream de eventos

## Uso de Server-Sent Events (SSE) com WebFlux para lidar com a necessidade de atualizações em tempo real em aplicações reativas.

O SSE permite que o servidor envie atualizações automaticamente para o cliente por meio de uma conexão HTTP, sendo útil para dashboards, notificações e feeds de redes sociais.

Na prática, demonstra como implementar o SSE em uma API para transmitir eventos por categoria. Vamos criar um endpoint que retorna um `Flux` de eventos filtrados por tipo, com um atraso de alguns segundos para simular atualizações em tempo real.

## Tratamento de grandes eventos em tempo real
Vamos tratar a situação mencionada anteriormente: quando temos um evento muito grande, como a compra de ingressos que esgotam rapidamente, precisamos de uma fila para manutenção e propagação das alterações de forma instantânea, em tempo real.

Um dos recursos que o WebFlux fornece para isso é o **SSE (Server-Sent Events)**. Introduzimos um pouco o assunto ao utilizar a seguinte anotação:

```java
@GetMapping // (produces = MediaType.TEXT_EVENT_STREAM_VALUE)
```
A ideia é que o stream faça as atualizações. O SSE permite que nosso servidor envie atualizações automáticas através de uma conexão HTTP, de forma que aconteçam em tempo real, para aplicações que precisam dessa atualização exata na interface do usuário, como dashboards, notificações, feeds de redes sociais, e no nosso caso, para atualizar a disponibilidade de ingressos em tempo real.

## Implementação do SSE na API
O SSE é unilateral. Uma vez que o cliente se conecta ao servidor, apenas o servidor envia atualizações. Se o cliente precisar enviar dados de volta, ele fará outra conexão HTTP.

Vamos verificar isso na prática. Retiraremos a anotação do GetMapping e criaremos outra.

O exemplo que usaremos nesta aula será dos exemplos, para transmitir eventos por uma determinada categoria. Se selecionarmos apenas shows, ele deve trazer todos os shows, e ao cadastrar um novo, ele deve ser incluído.

No arquivo `EventoController`, vamos criar um novo `GetMapping`:

```java
@GetMapping(value = "/categoria/{tipo}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<EventoDto> obterPorTipo(@PathVariable String tipo) {
      return servico.obterPorTipo(tipo);
}
```
No método `obterPorTipo`, utilizamos `PathVariable` para converter o tipo para maiúsculas, e retornamos um `Flux` dos eventos que o serviço fornecer. Chamamos `servico.obterPorTipo` e passamos o tipo. Se o método não existir, a IDE pode criá-lo na `EventoService`.

No arquivo `EventoService`, devolvemos o tipo de evento baseado em um `Enum`. Utilizamos `TipoEvento.valueOf(tipo.toUpperCase())` para converter o tipo e buscar o evento correspondente. Retornamos `repositório.findByTipo(tipoevento)` e mapeamos para `ToDTO`.

```java
public Flux<EventoDto> obterPorTipo(String tipo) {
      TipoEvento tipoEvento = TipoEvento.valueOf(tipo.toUpperCase());
      return repositorio.findByTipo(tipoEvento)
                        .map(EventoDto::toDto);
}
```

No repositório, criamos um método que devolve um `Flux` de evento:

```java
public interface EventoRepository extends ReactiveCrudRepository<Evento, Long> {
    Flux<Evento> findByTipo(TipoEvento tipoEvento);
}
```

Em seguida, na `controller`, alteramos para devolver o `Flux` de eventos em forma de stream. No método `obterPorTipo`, ao invés de devolver diretamente servico.`obterPorTipo`, fazemos `Flux.from(servico.obterPorTipo(tipo))`. E vamos pedir um delay de alguns segundos para que possamos ver o servidor fazendo esse envio de eventos segundo a segundo, colocaremos 4 segundos:

```java
@GetMapping(value = "/categoria/{tipo}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<EventoDto> obterPorTipo(@PathVariable String tipo) {
      return Flux.from(servico.obterPorTipo(tipo)
              .delayElements(Duration.ofSeconds(4));
}
```    

## Testando a aplicação com SSE
Executamos a aplicação e verificamos no Postman. Ao solicitar `GET http://localhost:8080/eventos`, todos os eventos são mostrados. Ao solicitar `GET http://localhost:8080/eventos/categoria/show`, apenas os shows são exibidos.

Cadastramos um novo show e verificamos se ele é recuperado:

```
POST http://localhost:8080/eventos/
```

```json
{
  "tipo": "SHOW",
  "nome": "Kiss",
  "data": "2025-05-01",
  "descricao": "Um evento para pessoas que curtem rock e amam a maior banda de todos os tempos"
}

```
> Observamos que o SSE está enviando, mas não propagando mudanças, pois o novo show que cadastramos não apareceu.

## Conclusão
Foi possível verificar que o SSE está enviando os eventos, mas não está propagando as mudanças em tempo real, ou seja, novos eventos cadastrados não são exibidos automaticamente. Esse problema será abordado a seguir.

## Para saber mais: Server-Sent Events
Server-Sent Events (SSE) é uma tecnologia que permite que um servidor envie atualizações automáticas para um cliente via uma única conexão HTTP. É útil para aplicações que precisam de atualizações contínuas do servidor, como notificações em tempo real, feeds de dados ao vivo ou atualizações de estado de aplicativos.

Funcionamento
Conexão unidirecional: Diferente do WebSocket, que é bidirecional, o SSE é unidirecional. O servidor pode enviar dados para o cliente, mas o cliente não pode enviar dados de volta pela mesma conexão.

Conexão persistente: O cliente abre uma conexão HTTP com o servidor, que permanece aberta, permitindo que o servidor envie eventos sempre que novos dados estiverem disponíveis.

Formato de dados: Os dados são enviados como texto simples, com eventos separados por duas novas linhas. Cada evento pode conter um ou mais campos de dados.

Confira um exemplo de implementação com o Spring WebFlux:

```java
import org.springframework.http.MediaType;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
import reactor.core.publisher.Flux;
import java.time.Duration;
import java.util.stream.Stream;

@RestController
public class SseController {

@GetMapping(path = "/sse", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> streamEvents() {
      return Flux.fromStream(Stream.generate(() -> "Evento: " + System.currentTimeMillis()))
        .delayElements(Duration.ofSeconds(1));
    }
}
```

Nesse código, criamos um controlador para lidar com as requisições SSE. Estamos criando um Flux que gera eventos a cada segundo. Cada evento é uma string contendo um timestamp atual.

Existem diversas maneiras de consumir SSE, vamos exemplificar de duas formas:

1 - Diretamente pelo html, usando a API EventSource para receber os eventos:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>SSE Example</title>
</head>
<body>
    <div id="events"></div>
    <script>
        const eventSource = new EventSource('/sse');

        eventSource.onmessage = function(event) {
            const newElement = document.createElement("div");
            newElement.textContent = event.data;
            document.getElementById("events").appendChild(newElement);
        };
    </script>
</body>
</html>
```
2 - Também através de outra aplicação, utilizando o WebClient:

```java
public void consumirSSE() {
    WebClient client = WebClient.create("http://localhost:8080/sse");
    ParameterizedTypeReference<ServerSentEvent<String>> type
     = new ParameterizedTypeReference<ServerSentEvent<String>>() {};

    Flux<ServerSentEvent<String>> eventStream = client.get()
      .retrieve()
      .bodyToFlux(type);

    eventStream.subscribe(
      content -> logger.info("Time: {} - event: name[{}], id [{}], content[{}] ",
        LocalTime.now(), content.event(), content.id(), content.data()),
      error -> logger.error("Error receiving SSE: {}", error),
      () -> logger.info("Completed!!!"));
}

```
### Alguns benefícios e limitações do SSE:

* Benefícios:

  Simplicidade de implementação.
Suporte nativo nos navegadores modernos.
Escalável para muitos clientes (comparado com WebSockets em alguns casos).

* Limitações:
  
  É unidirecional, pois apenas o servidor pode enviar dados.
Tem suporte limitado em navegadores antigos.
Pode ser menos eficiente que WebSockets para casos de uso bidirecional.
Server-Sent Event é uma ótima escolha para aplicações que necessitam de um fluxo contínuo de dados do servidor para o cliente, com uma implementação simples e eficiente usando Spring WebFlux.


