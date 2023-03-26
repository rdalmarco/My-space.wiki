![image](https://user-images.githubusercontent.com/111667173/227752858-30ee17b8-ffec-48d2-8117-61b8ab5b0893.png)

# Criando um relacionamento entre a playlist e a música, onde uma playlist pode ter várias músicas

* OneToMany: Um para muitos.

* MappedBy: Tabela do relacionamento.

* Cascade = cascadeType.all: Define que quando atualizar uma entidade todas as entidades a ela relacionada serão atualizadas, por exemplo, atualizei uma playlist, todas a músicas relacionadas a ela serão atualizadas.