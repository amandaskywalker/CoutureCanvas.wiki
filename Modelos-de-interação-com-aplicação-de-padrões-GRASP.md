DIAGRAMA ATUALIZADO:
![Sequence diagram](https://github.com/amandaskywalker/CoutureCanvas/assets/54778522/b999f93c-ccb4-444a-bb2a-26f2c8e5490d)



Os padrões GRASP foram aplicados no diagrama de sequência de projeto da seguinte maneira:
* Fabricação:
  O método criarNovoProjeto() na classe ctl e o método criarProjeto() na classe Projeto usam o princípio Fabricação. Ele é usado para criar objetos sem especificar a classe exata de objeto que será criada. Neste caso, os métodos de fábrica são usados para criar novos projetos, o que ajudar a encapsular o processo de criação e tornar o sistema mais flexível.

* Controlador: 
  A classe ctl (controlador) esta implementando o padrão Controlador. Ele é usado para separar a lógica do aplicativo da camada de apresentação. O controlador atua como intermediário entre a interface do usuário (telaAplicação) e a lógica de negócios (Projeto). Essa separação de preocupações torna o sistema mais modular, escalável e fácil de manter.

* Acoplamento Baixo:
   Há acoplamento fraco entre as classes, pois a classe ctl (Controlador) atua como intermediária entre as classes telaAplicação e Projeto. Essa separação ajuda a reduzir a dependência entre as classes, facilitando a manutenção e a modificação.

* Indireção:
  O diagrama mostra o uso de indireção na forma da classe ctl, que atua como intermediária entre as classes telaAplicação e Projeto. Essa indireção proporciona maior flexibilidade e boa manutenção, pois alterações em uma classe não afetam diretamente as outras classes.

* Criador:
  Representado pelo método criarProjeto() e criarNovo Projeto(), esses métodos encapsulam a criação de objetos de projeto, fornecendo uma interface simples para criar objetos, enquanto oculta a lógica de criação real. Isso permite que a criação de objetos seja centralizada e controlada, facilitando a manutenção e a extensibilidade do código.

As aplicações GRASP podem ser melhor ilustradas se observadas ao lado de um diagrama de sequência que não as possui, como encontrado [aqui](https://github.com/amandaskywalker/CoutureCanvas/wiki/bonus-%E2%80%90-diagrama-de-sequencia-inicial) para comparação.

    

