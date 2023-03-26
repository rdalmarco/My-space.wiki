# No JPA, o [EntityManager] é a classe responsável por gerenciar o ciclo de vida das entidades.

Essa classe é capaz de:

## Localizar entidades por meio do método find (que as localiza por meio de suas chaves primárias). Por exemplo, se Funcionario for uma classe de entidade (anotada com [@Entity] e quisermos obter o Funcionario de id = 123:

`EntityManager em = ...;`
`Funcionario f1 = em.find(Funcionario.class, 123);`

## Executar consultas usando [JPQL] ou mesmo SQL nativo. Por exemplo:

`String jpql = "SELECT f FROM Funcionario f WHERE f.empresa = :emp";`

`EntityManager em = ...;`

`Empresa emp = ...;`

`List<Funcionario> funcionariosDaEmpresa = em`
        `.createQuery(jpql, Funcionario.class)`
        `.setParameter("emp", emp);`
        `.getResultList();`

## Persistir entidades. Por exemplo:

`EntityManager em = ...;`

`Funcionario f = new Funcionario();`

`f.setNome("João Silva");`

`em.persist(f);`

## Atualizar entidades no banco de dados. Por exemplo:

`EntityManager em = ...;`

`Funcionario f = em.find(Funcionario.class, 123);`

`f.setCorFavorita("Amarelo");`

`em.merge(f);`

## Atualizar entidades a partir do banco de dados. Por exemplo:

`EntityManager em = ...;`

`Funcionario f = em.find(Funcionario.class, 123);`

// ...
// ... Algum outro processo altera o estado do funcionário 123 aqui.
// ...

## // Atualiza o estado da instância na memória de acordo com o que há no banco de dados.
`em.refresh(f);`

## Remover entidades do banco de dados. Por exemplo:

`EntityManager em = ...;`

`Funcionario f = em.find(Funcionario.class, 123);`

`em.remove(f);`
