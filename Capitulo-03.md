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

# Propagando as mudanças
Agora vamos aprender como propagar as mudanças em tempo real em nossa aplicação reativa utilizando o `Sink` do projeto Reactor.

Primeiro, foi demonstrado como criar um `Sink` para unificar os novos eventos cadastrados à fonte de dados que enviamos para o cliente. Em seguida, alteramos o método `GET` para mesclar os eventos existentes com os eventos do `Sink`, garantindo que as atualizações em tempo real sejam incluídas no fluxo de dados.

Além disso, modificamos o método `POST` para enviar os eventos recém-cadastrados para o `eventoSink`, garantindo que todos os clientes conectados recebam as atualizações em tempo real.

Por fim, realizamos um teste prático para verificar se a propagação das mudanças estava funcionando corretamente, cadastrando um novo show e verificando se ele era exibido automaticamente no `GET`.

## Alterando a injeção de dependencia da Controller
Uma vez que percebemos que os eventos não estão propagando suas mudanças — conseguimos exibir todos os shows, mas o que acabamos de criar não foi propagado para visualização em tempo real — Precisamos alterar o código para que isso aconteça.

Para isso, utilizaremos um tipo de componente chamado `Sink`, que será um ponto de entrada para enviar o novo evento cadastrado e unificá-lo à fonte de dados que estamos enviando para o cliente.

Na prática, utilizaremos o seguinte: no construtor, criaremos um construtor para a *controller*. Vamos remover o `@AutoWired` do EventoService, declará-lo como final e incluir um novo atributo, private final `Sinks`, que é do projeto `reactor`, que fará um Sink de muitos, no nosso caso, um `Flux` de `EventoDTO`. Chamaremos isso de `EventoSink`.

```java
private final EventoService servico;
private final Sinks.Many<EventoDto> eventoSink;
```

Criamos o construtor,selecionaremos apenas a opção **"servico:EventoService"**, pois o Sink vamos declarar na inicialização.

Em seguida, vamos inserir o `this`.

```java
private final EventoService servico;
private final Sinks.Many<EventoDto> eventoSink;

public EventoController(EventoService servico) {
        this.servico = servico;
        this.eventoSink = Sinks.many().multicast().onBackpressureBuffer();
}
```

Vejamos o que significa esse `Sinks.many().multicast().onBackpressureBuffer()`. Isso significa que sincronizaremos vários novos eventos para o cliente. Quando usamos a palavra `multicast`, estamos dizendo que ele fará um broadcast, enviando para todos os clientes conectados. Se várias pessoas estiverem conectadas ao servidor, ele enviará a mesma propagação de mudanças para todos, o que é necessário no caso da fila de ingressos. Por exemplo, informar às pessoas "Você está na posição tal", "Agora só restam 50 ingressos". O `multicast` significa que enviará para todos os novos clientes conectados.

O `onBackpressureBuffer()` é um conceito fundamental na programação reativa, lidando com a capacidade dos clientes de consumir dados e do servidor de enviá-los.

Muitas vezes, o poder de envio do servidor é maior do que o poder de consumo do cliente. Com o ***WebFlux***, conseguimos controlar na programação reativa como isso acontecerá de forma equilibrada, **evitando sobrecarga**.

> Ao declarar o `Sink` dessa maneira, prevenimos que um consumidor receba mais eventos do que consegue consumir, evitando sobrecarga.

## Alterando o getMapping e o POST
Com isso declarado, precisamos alterar nosso método de obtenção por tipo e, ao gravar, quando cadastrarmos um novo evento, devemos enviá-lo também para o fluxo. Faremos uma alteração no `getMapping` da categoria e no método `POST`.

Para o `getMapping`, ele continuará com a mesma declaração, mas em vez de `flux.from`, faremos um flux.merge, misturando o que já era enviado com o evento `Sink` que estiver no fluxo, com as informações enviadas em tempo real.

No merge, teremos dois parâmetros: o primeiro permanecerá como `obterPorTipo` e o segundo será `eventoSink.asFlux()`. O `delay` continuará com 4 segundos.

```java
@GetMapping(value = "/categoria/{tipo}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<EventoDto> obterPorTipo(@PathVariable String tipo) {
        return Flux.merge(servico.obterPorTipo(tipo), eventoSink.asFlux())
                        .delayElements(Duration.ofSeconds(4));
}
```

O segundo passo, uma vez que o `GET` já junta as duas coisas, é no cadastro no `PostMapping`. Precisamos pedir para que ele envie o evento cadastrado também para o `evento Sink`.

Se estiver sendo enviado para algum cliente, o que cadastramos também será enviado, fazendo um merge dos eventos buscados no banco e o recém-cadastrado. Isso é exatamente o que queremos. Se estivermos buscando uma lista de shows e alguém cadastrar um show, queremos que o novo show apareça também.

Usaremos o `doOnSuccess`. Se o cadastro foi feito com sucesso, ele vai enviar esse evento para o `eventoSink`.

```java
@PostMapping
public Mono<EventoDto> cadastrar(@RequestBody EventoDto dto) {
        return servico.cadastrar(dto)
                        .doOnSuccess(e -> eventoSink.tryEmitNext(e));
}
```

* Com essas alterações, teoricamente, já atenderemos ao que precisamos.

* Antes de executar a aplicação, no Postman, vamos inserir um novo POST de show.

```json
{
  "tipo": "SHOW",
  "nome": "Red Hot Chilli Peppers",
  "data": "2025-05-02",
  "descricao": "Um evento para pessoas que curtem rock"
}
```

Faremos o `GET` e tentaremos um `POST` no show do Red Hot Chilli Peppers enquanto estivermos obtendo o `GET` de show. Se implementado corretamente, ele também transmitirá o show recém-cadastrado.

Executaremos a aplicação e faremos o teste.


## Teste
No Postman, faremos a requisição, limparemos as mensagens e executaremos novamente. Na categoria show, ele começará a enviar, e cadastraremos o show do Red Hot Chilli Peppers.

Diferentemente da implementação anterior, onde a conexão abria e fechava, aqui ela se manteve.

Agora, ele está enviando automaticamente, no instante em que cadastramos um novo show.

```json
{
  "id":17,
  "tipo":"SHOW",
  "nome":"Red Hot Chilli Peppers",
  "data":"2025-05-02",
  "descricao":"Um evento para pessoas que curtem rock"
}
```  
Conseguimos fazer a propagação da mudança: cadastramos no banco e imediatamente o `GET` trouxe.

Essa técnica tem muitas vantagens. Com ***SSE***, temos uma conexão persistente, usando uma conexão **HTTP** que não precisa abrir e fechar, podendo ficar ativa. Ela permite que o servidor mande atualizações constantemente.

O formato de dados é simples, como uma linha de texto, rápido e sem problemas para envio. Há o benefício de reconexão automática, com a maioria dos navegadores suportando ***SSE***. Quando há perda de conexão, ele tenta reconectar automaticamente. Fizemos isso de forma simples usando ***WebFlux***.

O **Spring** é um framework poderoso, oferecendo recursos para criar aplicações poderosas de forma simples. Usamos anotações, mas poderíamos ter feito com programação funcional também.

# Para saber mais: utilizando streaming de eventos

Como vimos ao longo dessa aula, event streaming (transmissão de eventos) é uma abordagem de processamento de dados em que eventos são capturados e transmitidos em tempo real à medida que ocorrem. Isso permite que as aplicações respondam instantaneamente a esses eventos, tornando-as mais reativas e escaláveis.

No contexto de uma aplicação Spring, o event streaming pode ser implementado usando várias tecnologias, como **Apache Kafka, RabbitMQ e Spring WebFlux para streams HTTP**.

O event streaming envolve a captura de eventos (ações ou ocorrências significativas) em tempo real e a transmissão desses eventos a consumidores interessados. Um evento pode ser qualquer coisa, desde uma transação financeira até uma mudança no estado de um objeto.

## Situações em que geralmente utilizamos a abordagem de event streaming:

* Processamento em tempo real: Quando há necessidade de processar dados em tempo real. Por exemplo, monitoramento de sensores IoT, rastreamento de transações financeiras, notificações ao vivo, atualizações de status e análise de logs em tempo real.
* Desacoplamento de serviços: Event streaming permite que diferentes componentes do sistema sejam desenvolvidos e escalados independentemente.
* Escalabilidade e resiliência: Tecnologias de streaming como Kafka são projetadas para lidar com grandes volumes de dados e alta taxa de transferência.
* Microsserviços: Amplamente utilizado nesse tipo de arquitetura, em que diferentes serviços podem se comunicar através de eventos, permitindo uma arquitetura mais flexível e resiliente.
* Auditoria e rastreamento: Eventos são naturalmente uma forma de log que pode ser reproduzida para auditorias.

## Algumas tecnologias comuns para event streaming são:

* **Apache Kafka:** Kafka é um dos sistemas de event streaming mais populares atualmente. Altamente escalável e durável, usado para construir pipelines de dados em tempo real e aplicações de streaming.

* **RabbitMQ:** É um broker de mensagens que também pode ser usado para event streaming. É conhecido pela sua flexibilidade e suporte a diferentes padrões de mensagens.

* **Spring WebFlux:** Para cenários mais leves em que o streaming de eventos HTTP é suficiente. Ideal para aplicações web reativas que precisam de atualizações em tempo real.


