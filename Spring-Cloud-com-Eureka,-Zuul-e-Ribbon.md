Bem vindo a wiki do repositório eureka-zuul-ribbon!



Projeto criado para demonstrar como, utilizando os recursos do framework **Spring Cloud**, construímos na nuvem, aplicativos distribuídos em uma **arquitetura de microsserviços com balanceamento de carga**.

![Arquitetura do Projeto](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Load%20Balancer%20Ribbon.png)

Construímos as seguintes aplicações:

1. Servidor de configurações;
2. Servidor de Registro e Descoberta Eureka;
3. Servidor de Proxy Zuul;
4. Microsserviço Order;
5. Microsserviço Customer.

Aqui, veremos ainda, como fazer as configurações básicas para que essas aplicações trabalhem em conjunto utilizando os recursos do **Ribbon** que é um balanceador de carga do lado do cliente, que lhe dá muito mais controle sobre o comportamento de clientes HTTP e TCP.

### Balanceamento de Carga : Tradicional

Para garantir um ambiente satisfatório e otimizado, o tráfego de entrada de rede em uma nuvem é distribuído por um grupo de serviços. Esses serviços de back-end são referidos como farm de servidores ou pool de servidores. Com mais distribuição entre os servidores, há menos chances de lentidão devido a um servidor ficar sobrecarregado.

Aplicações que tem elevado grau de solicitações diariamente, utilizam o recurso de balanceamento de carga, que impede os servidores ficarem sobrecarregados quando há um estouro de solicitações. Um balanceador de carga envia estas solicitações de forma distribuída para servidores, que podem respondê-las com a máxima velocidade e desempenho.

Na sua maioria, esses recursos são implementados e configurados, incluindo novos servidores no ambiente e tem o seu endereço IP e Porta registrados no lado do servidor de forma manual, o que deixa o processo trabalhoso e propenso a falhas, por alguma configuração errada.

### Balanceador de Carga do Lado do Cliente: Ribbon

Para resolver os problemas do balanceamento de cargas tradicional, foi criado o balanceamento de carga do lado do cliente como componentes incorporados e agrupados em aplicativos no ambiente distribuído na nuvem, assim não precisamos implementá-los em servidores separados.

Sabemos que na arquitetura de microsserviços, temos que desenvolver vários microsserviços e cada um deles poderá ter múltiplas instâncias no ecossistema, para garantir a máxima performance do ambiente. A complexidade de gerenciar essas várias instâncias foi superada utilizando o **padrão de registro e descoberta**. No nosso projeto, utilizamos o **Eureka da Netflix**, mas no framework **Spring Cloud** temos ainda o `Consul`, `Zookeeper`, entre outros. 

Para um microsserviço se comunicar com outro, geralmente procura o registro desse recurso usando o cliente de descoberta, onde o servidor Eureka, retorna a lista de todas as instâncias do microsserviço de destino, ao requisitante. Então, fica na responsabilidade do microsserviço requisitante escolher para qual instância enviar a solicitação.

É aqui onde entra o **balanceamento de carga do lado do cliente**, que automaticamente lida com as complexidades em torno dessa situação e delega à instância apropriada de maneira balanceada.

Como estamos utilizando o **Zuul API Gateway** e ele usa internamente o **Ribbon Load Balancer**, não há quase nada que precise ser feito para que esse balanceador de carga funcione.

Para entender como funciona os servidores de **descoberta** e **Gateway**, visite a [Wiki](https://github.com/wwenceslau/spring-cloud/wiki/Spring-Cloud---Objetivo) do meu repositório do demonstração **Spring Cloud**.

## Vamos ao projeto

No nosso projeto, estaremos criando dois microsserviços, um de **Pedidos** `(order-service)` e outro de **Clientes** `(customer-service)`, onde ao subirmos duas instâncias de cada um deles, serão registrados no servidor de descoberta e ficarão disponíveis para serem utilizados, sendo chamados pelos clientes através do nosso servidor de gateway zuul.

O **Eureka** terá o **Ribbon** incorporado e configurado, mas será através do **Zuul**, que carregará a lista das instâncias disponíveis no servidor de descoberta, onde o encaminhamento das solicitações dos clientes para o microsserviço irá acontecer. 
O **Ribbon**, para escalar qual das instâncias atenderá ao chamado, utiliza internamente o algoritmo [Round-robin](https://pt.wikipedia.org/wiki/Round-robin).


## Configurando os microsserviços

![Order Service yml](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Service%20yml%20file.png)

No arquivo de configuração dos microsserviços de pedidos e clientes, devemos adicionar os seguintes parâmetros:

1. Definindo a propriedade `ribbon.eureka.enabled` para `true` ativar explicitamente o uso do **Ribbon** no Eureka, servidor de descoberta;
2. Definindo a propriedade `ribbon.ServerListRefreshInterval` informamos o intervalo para atualizar a lista de servidores da origem;
3. Definindo a propriedade `ribbon.ConnectTimeout` informamos o tempo limite usado pelo Apache HttpClient;
4. Definindo a propriedade `ribbon.ReadTimeout` informamos o tempo limite de leitura usado pelo Apache HttpClient;

Além dessas propriedades que foram incluídas, a propriedade relacionada a porta `server.port` que será usada no servidor, deve ser ajustada para `${PORT:0}`. Desta forma, poderá identificar se o valor para a porta foi informado no momento da inicialização da aplicação ou se será definida aleatoriamente e automaticamente pelo eureka, no momento do registro.


![Order service application](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Service%20Application.png)

Após realizar as configurações, será necessário alterar as classes **OrderServiceApplication.java** e **CustomerServiceApplication.java**, incluindo o bean do `RestTemplate` e adicionando a anotação `@LoadBalanced`. Isso informa ao **Spring Cloud** que queremos aproveitar o suporte ao balanceamento de carga fornecido, neste caso, pelo **Ribbon**.


![Order controller](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Controller.png)

Nas classes controlador do pedido e do cliente, **OrderController.java** e **CustomerController.java**, vamos fazer a injeção de dependência do spring para o `RestTemplate`, também informando a anotação `@LoadBalanced`.

### Vamos aos primeiros testes

Para prosseguir com os testes, garanta que os passos iniciais devem ser executados e as aplicações estejam rodando perfeitamente:

1. Iniciar o servidor de configurações `config-server`;
2. Iniciar o servidor de descoberta `discovery-server`;
3. Iniciar o servidor de proxy `gateway-server`;

Com todas as aplicações rodando adequadamente, poderemos enviar solicitações HTTP para os microsserviços através do **Zuul API Gateway**.


![Run Config Change](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Run%20Configuration%20Change%20Port.png)

Agora, utilizando o **Run Configuration** do STS, podemos iniciar o microsserviço de pedido, informando portas diferentes para cada instância, incluindo a propriedade **PORT** com os valores para as portas que devem ser usadas.

Se nenhum valor for informado para a porta, o eureka irá incluir aleatoriamente a configuração de uma porta para cada instância do microsserviço. Falaremos mais sobre isso posteriormente.


![Eureka 1](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Eureka%20Server.png)

No dashboard do eureka, veremos para o microsserviço de pedido, um endpoint para cada porta informada, separadas por vírgula. Além disso, observe que o contador de **AMIs** do microsserviço aumentou, onde temos dois **AMIs** em execução. Se uma nova instância iniciar em uma porta diferente, o contador de **AMIs** aumentará novamente.

Nos certificando de consumir os recursos dos microsserviços através do **Zuul**, executando através do browser o endpoint `http://localhost:8763/order-service/order/active`, observamos abaixo que as portas mudam de acordo com a execução da requisição, indicando que o balanceamento de carga está funcionando. 

![Order port 3333](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%203333.png)

![Order port 3334](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%203334.png)


Continuando com o desenvolvimento do projeto, agora ajustamos o microsserviço de cliente incluindo o consumo do microsserviço de pedido e da mesma forma, garantimos que a requisição deve ser realizada também pelo Zuul.

![Customer Controller](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Customer%20Controller.png)

Novamente, utilizando o **Run Configuration** do STS, podemos iniciar o microsserviço de cliente, informando portas diferentes para cada instância, incluindo a propriedade **PORT** com os valores para as portas que devem ser usadas, mas no nosso teste precisamos apenas de uma instância ativa para consumir o microsserviço de pedido através dela.

![Eureka 2](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Eureka%20Server2.png)

No dashboard do eureka, veremos para o microsserviço de cliente apenas um endpoint e para o de pedido, dois endpoints foram registrados, separadas por vírgula. Além disso, observe que o contador de **AMIs** do microsserviço de cliente registra apenas uma instância e o de pedido aumentou, onde temos dois **AMIs** em execução.

Nos certificando de consumir os recursos dos microsserviços através do **Zuul**, executando através do browser o endpoint **http://localhost:8763/customer-service/customer/order/active**, estamos consumindo o `microsserviço de pedido` **{/order/active}** através do `microsserviço de cliente` **{localhost:8763/customer-service/customer}** e observamos abaixo que, as portas mudam de acordo com a execução da requisição, indicando que o balanceamento de carga está funcionando. 

![Order port 8101](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%208101%20called%20customer.png)

![Order port 8102](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%208102%20called%20customer.png)


### Eureka com portas aleatórias

No Eureka, se inciarmos uma instância com **0** para o número da porta, um recurso interno gera um número de porta aleatória para o microsserviço.

Este recurso faz com que, quando usamos o **server.port=0** para atribuir um número de porta aleatória a um microsserviço, ao iniciar várias instâncias do mesmo microsserviço, todas as solicitações são roteadas para o mesmo número de porta, que é **0**. Como o número da porta aleatória é atribuído ao microsserviço depois de registrada a instância no eureka, temos um efeito indesejado onde, cada instância iniciada com o mesmo `nome` e o mesmo `server.port=0` simplesmente substitui o registro anterior, no servidor de descoberta.

Para evitar esse efeito, adicione a seguinte propriedade **eureka.instance.instance-id= ${spring.application.name}:${spring.application.instance_id:${random.value}}** ao arquivo de propriedades do microsserviço, para que cada instância que inicialize tenha um ID de instância exclusivo no servidor de descoberta.

![Run Configuration Identifier](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Run%20Configuration%20Identifier.png)

Agora, utilizando o **Run Configuration** do STS, podemos iniciar o microsserviço de pedido, sem informar portas diferentes para cada instância e sim permanecer o valor **0** como número das portas.

![Eureka Server 3](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Eureka%20Server3.png)

No dashboard do eureka, veremos para o microsserviço de pedido, um endpoint para cada porta aleatória é identificada, separadas por vírgula. Além disso, observe que o contador de **AMIs** do microsserviço aumentou, onde temos dois **AMIs** em execução.

Se executarmos os mesmos testes anteriores, sempre retornaria o **0** como número da porta, mesmo que o balanceamento de carga esteja em funcionamento. Para resolver o problema, criamos uma propriedade para receber um identificador para cada instância, independente do eureka.

Nos certificando de consumir os recursos dos microsserviços através do **Zuul**, executando através do browser o endpoint `http://localhost:8763/order-service/order/active`, observamos abaixo que os identificadores mudam de acordo com a execução da requisição, indicando que o balanceamento de carga está funcionando, mesmo que internamente no eureka, as portas estão registradas com zero. 

![Order service identificador 1](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20identificador%208101.png)

![Order service identificador 2](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20identificador%208102.png)

Para ter acesso a todos os fontes relacionados ao projeto, acessem o repositório no [GitHub](https://github.com/wwenceslau/eureka-zuul-ribbon).

## Referências:

**Spring Cloud:** https://spring.io/projects/spring-cloud

**NetFlix OSS:** https://github.com/Netflix

**NetFlix/Ribbon:** https://github.com/Netflix/ribbon/wiki
