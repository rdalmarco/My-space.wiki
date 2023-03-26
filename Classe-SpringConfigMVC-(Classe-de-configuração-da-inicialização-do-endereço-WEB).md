![image](https://user-images.githubusercontent.com/111667173/227757406-c7432c39-90b3-4446-b0dc-af1d7a80e82e.png)

## Configurações

* Nela, nosso primeiro passo é decorá-la com a anotação @Configuration para indicar ao Spring que essa é uma classe de configuração. 

* Em seguida, é preciso estender a classe WebMvcConfigurer.

* Logo após, precisamos dizer ao Spring MVC qual o template engine que estamos utilizando. Isto é feito através de um bean. Com esse objetivo, programe o seguinte código: @Bean – utilizada em métodos de uma classe, geralmente marcada com @Configuration, indicando ao Spring Framework que deve invocar aquele método e gerenciar o objeto retornado por ele, ou seja, agora este objeto pode ser injetado em qualquer ponto da sua aplicação

* Com @Bean indicamos ao Spring que esse método deve ser chamado por ele e que ele deve gerenciar o objeto retornado; nesse caso um objeto do tipo SpringTemplateEngine.

* Então, dentro do método instanciamos um objeto do tipo SpringTemplateEngine, configuramos o template resolver desse objeto com o resolver injetado pelo Spring e passado por parâmetro e, por fim, retornamos o templateEngine a ser gerenciado pelo Spring.
Em resumo, com isso o Spring MVC já sabe que ele irá lidar com o Thymeleaf nas páginas web.

* Com a chamada a registry.addViewController(), estamos registrando um controller automático, definido pelo próprio Spring, para atender a requisições direcionadas à URL / e /home. E com a chamada a setViewName(), sempre que a aplicação receber uma requisição para um desses endereços, a view home, criada na última aula, será exibida.


