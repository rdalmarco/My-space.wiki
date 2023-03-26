# Sobre as classes de serviço: 
## É nesta camada que devemos programar, por exemplo, as regras de negócio.

![image](https://user-images.githubusercontent.com/111667173/227755843-4d2de06a-b1f0-4ac7-948d-64d8aa45efc4.png)

* O primeiro passo é decorar essa classe com a anotação @Service para indicar que ela representa uma classe de serviço.

* Também decoramos a classe com @Transactional. Lembra quando programamos a classe PlaylistDaoImpl e foi explicado que não precisamos nos preocupar com o controle de transações, isto é, que não precisamos nos preocupar em iniciar, commitar ou mesmo dar rollback em uma transação? Pois bem, a anotação @Transactional indica ao Spring que essa responsabilidade agora é dele e é que ele deve gerenciar as transações dos métodos dessa classe.

* Declaramos um atributo privado do tipo PlaylistDao e o anotamos com @Autowired. Com isso, nossa classe passa a depender de PlaylistDao e essa dependência será resolvida pelo Spring, via injeção de dependência. Dessa forma, uma instância de PlaylistDao será injetada nesse atributo quando a classe for criada. Por esse motivo, note que não foi preciso escrever algo como: new PlaylistDao(). Note ainda que o tipo desse atributo é uma interface, mas quando o Spring for injetar o objeto, a instância criada e gerenciada pelo container será de PlaylistDaoImpl. Dessa forma tornamos nosso código menos acoplado. O programador não precisa conhecer detalhes da implementação do DAO, mas apenas a sua interface. Isso facilita, entre outras coisas, uma possível troca do mecanismo de persistência, caso seja necessário persistir os dados em outro local, por exemplo. A interface continuará a mesma e assim, muito provavelmente, não será necessário fazer mudanças na camada de serviço.

* Uma curiosidade fica para as anotações @Transactional declaradas sobre os métodos recuperar() e recuperarPorId(). Note que passamos para elas o parâmetro readOnly= true. Isso indica ao Spring que as transações abertas nesses métodos são apenas para leitura, isto é, não haverá, ou pelo menos não deve haver, tentativas de mudança de dados no banco.

Agora você pode estar se perguntando: Por que não declaramos a anotação @Transactional no DAO, ao invés de declará-la em nosso service?

Anotamos as classes de serviço porque são essas classes que fazem uso dos DAOs e porque nos métodos da camada de serviço é comum fazermos várias chamadas a métodos dos DAOs para implementar as regras de negócio.