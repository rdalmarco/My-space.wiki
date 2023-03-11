Na classe modelo existem anotações para cada campo que será mapeado no banco. Algumas anotações:

As annotation são quase sempre colocadas em cima do atributo/classe/métodos que você deseja referenciar.

A annotation @Entity significa que uma classe é uma entidade (ou seja, ela é uma tabela no banco de dados). É a nossa classe principal, onde ficará os atributos dos objetos, construtores, getters e setters. Como é uma tabela, podemos declarar o nome dela usando @Table(name = ”TB_EXEMPLO”)

Para declarar o id único da classe, use a annotation @Id. Para gerar o id automaticamente, usa-se o @GeneratedValue(strategy = GenerationType.AUTO) e, embaixo, coloque @SequenceGenerator (name = “useraluno_sequence”, sequenceName = “user_seq_id”, allocationSize = 1), se utilizar banco de dados Oracle (pois possui tecnologia sequence). Caso esteja utilizando o MySQL, você terá que definir o valor inicial direto no banco de dados.

Colocando a annotation @NotBlank em cima de um atributo, você indica que este campo não poderá ser nulo (campo obrigatório).

O annotation @Lob permite receber textos muito longos no atributo.

Para formatar a data, use a annotation @JsonFormat (shape=JsonFormat.Shape.STRING, pattern=”dd-MM-yyyy”)

A annotation @Autowired realiza uma injeção de dependências (para poder usar as instâncias do repository)

Marcar uma classe com @Service, indica que ela será um bean gerenciado pelo Spring MVC (é um serviço).

O @Component é um dos estereótipos que define para o Spring que a classe será um bean gerenciado por ele. Existe outros tipos estereótipos, como @Service, @Controller, @Repositoy que podem ser utilizados também, de acordo com o objetivo e função da classe. A anotação @Component é mais genérica.

A anotação @PostConstructor ela é utilizada sempre que for preciso executar determinado método ao inicializar a aplicação, independente da classe ou entidade.

A anotação @Controller mostra que a classe controller será um bean gerenciada pelo Spring.

A anotação @RequestMapping determina qual método HTTP será utilizado e qual será sua URL. Por exemplo, em @RequestMapping(value = “/posts”, method = RequestMethod.GET) nós temos a URL “/posts” e o método HTTP será o GET (vai buscar informações do banco de dados e retorna-las). Algumas anotações possuem parâmetros para manipular um dado por vez (by Id) ou todos ao mesmo tempo (All). A partir do Spring Framework 4.3, surgiram novas anotações que expressam de forma mais clara o que cada método está fazendo, são eles:

o @GetMapping utiliza o verbo GET, buscando informações do banco.

o @PostMapping utiliza o verbo POST, para inserir novos dados no banco.

o @PatchMapping utiliza o verbo PATCH, fazendo modificações em campos do banco.

o @DeleteMapping utiliza o verbo DELETE, excluindo dados do banco;

O @PathVariable é utilizado quando o valor da variável é passada diretamente na URL, mas não como um parâmetro que você passa após o sinal de interrogação (?) mas sim quando o valor faz parte da url.

O @RequestParam é utilizado quando temos vários parâmetros passados por uma url (como nome e email).

O @RequestBody é usada para requisitar um corpo de argumentos em métodos HTTP.

O @Value indica um valor padrão inicial para um campo (permite configurar uma label).

O @Data (importado do Lombok) serve para gerar automaticamente os getters, settters, toString (não cria o construtor). Basta colocá-lo em cima da classe model para ativá-lo. Também é possível colocar o @Getter e o @Setter em cada um dos atributos (caso não queira gerar todos eles com o @Data).

O @AllArgsConstructor cria um construtor com todos os atributos e o @NoArgsConstructor cria um construtor sem atributos.

O @OneToMany(mappedBy = “categoria_id”) é inserido em cima de um atributo, e informa que o registro de uma entidade está relacionado com vários registros de outra entidade. O mappedBy fica dentro do @OneToMany e é usado no lado fraco do relacionamento e faz com que o relacionamento seja bidirecional.

O @ManyToOne é inserido em cima de um atributo, informa um tipo de relacionamento muitos para um (vários registros de uma entidade estão relacionados com um registro de outra entidade).

A anotação @JoinColumn indica que a classe/atributo na qual você está utilizando-a é a dona ou o lado forte do relacionamento. Isso apenas adiciona uma coluna estrangeira ao lado forte.

O @JoinTable é utilizado para criar uma referência entre duas tabelas. Por exemplo, vamos supor que nós temos as tabelas de Aluno e Faculdade, e que cada faculdade terá vários alunos, mas o aluno vai estudar em apenas uma faculdade. Nesse caso, vamos precisar de uma terceira tabela para fazer o mapeamento dos alunos para a faculdade. Esta tabela intermediária (vamos chamar de Faculdade_Aluno) vai possuir duas chaves estrangeiras (uma de Aluno e outra de Faculdade) para ligar as três tabelas. Para fazermos o mapeamento desta situação, utilizamos a anotação @JoinTable no Spring. Segue um exemplo:

@JoinTable(name=”faculdade_aluno”,

joinColumns = {@JoinColumn(name = “faculdade_id”,

referencedColumnName = “id”)},

inverseJoinColumns = {@JoinColumn(name = “aluno_id”,

referencedColumnName = id”)})