Bem vindo a wiki do repositório eureka-zuul-ribbon!

**AINDA EM EDIÇÃO**

Projeto criado para demonstrar como, utilizando os recursos do framework **Spring Cloud**, construímos na nuvem, aplicativos distribuídos em uma arquitetura de microsserviços com balanceamento de carga.

![Arquitetura do Projeto](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Load%20Balancer%20Ribbon.png)

Construímos as seguintes aplicações:

1. Servidor de configurações;
2. Servidor de Registro e Descoberta Eureka;
3. Servidor de Proxy Zuul;
4. Microsserviço Order;
5. Microsserviço Customer.

Veremos, ainda, como fazer as configurações básicas para que essas aplicações trabalhem em conjunto utilizando os recursos do **Ribbon** que é um balanceador de carga do lado do cliente, que lhe dá muito mais controle sobre o comportamento de clientes HTTP e TCP.


![Eureka 1](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Eureka%20Server.png)

![Run Config Change](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Run%20Configuration%20Change%20Port.png)

![Gateway Server](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Gateway%20server%20yml.png)

![Order Service yml](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Service%20yml%20file.png)

![Order service application](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Service%20Application.png)

![Order controller](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Controller.png)

![Order port 3333](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%203333.png)

![Order port 3334](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%203334.png)

![Eureka 2](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Eureka%20Server2.png)

![Customer Controller](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Customer%20Controller.png)

![Order port 8101](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%208101%20called%20customer.png)

![Order port 8102](https://github.com/wwenceslau/eureka-zuul-ribbon/blob/master/docs/Order%20Port%208102%20called%20customer.png)

Em construção
