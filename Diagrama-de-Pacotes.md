![Diagrama sem nome (1)](https://github.com/amandaskywalker/CoutureCanvas/assets/54778522/b19f9103-7bba-4ef9-b224-fd884c36b1da)

A Arquitetura Limpa é um estilo de arquitetura de software que enfatiza a separação de preocupações e a organização do código em camadas concêntricas. Ela ajuda a manter o código mais organizado, facilitando a compreensão, a manutenção e o teste do software.

Na Arquitetura Limpa, o código é dividido em várias camadas, cada uma com uma responsabilidade específica. As camadas mais internas contêm as regras de negócio e as entidades principais do sistema, enquanto as camadas externas lidam com detalhes de implementação, como a interface do usuário e o acesso a bancos de dados. São elas:

* Apresentação (Presentation): O pacote contém os componentes responsáveis pela interface com o usuário (como a InterfaceGrafica). Ele lida com a interação direta do usuário com a aplicação, apresentando informações e recebendo entradas.

* Negócio (Business): Aqui estão os componentes relacionados à lógica de negócio da aplicação. O Autenticador cuida da autenticação de usuários, enquanto o GerenciadorUsuarios e o GerenciadorModelos3D lidam com a gestão de usuários e modelos 3D, respectivamente.

* Sistema de Suporte (Support System): Este pacote contém componentes que dão suporte às operações da aplicação. O ServidorAPI fornece uma interface para comunicação com outras aplicações ou serviços, enquanto o ServiçoArmazenamentoArquivos lida com o armazenamento de arquivos relacionados à aplicação.

* Banco de Dados (Database): Aqui está o componente SGBD, que representa o Sistema de Gerenciamento de Banco de Dados. Ele é responsável por gerenciar o acesso e a manipulação dos dados persistentes utilizados pela aplicação.

# Apresentação:

* InterfaceGrafica: Este módulo é responsável por toda a interação com o usuário, fornecendo uma interface gráfica amigável para interagir com o sistema. Aqui estão incluídas as telas, formulários e elementos visuais que os usuários utilizam para acessar e manipular os recursos do sistema.

# Negócio:

* Autenticador: Este módulo trata da autenticação de usuários, garantindo que apenas usuários autorizados tenham acesso aos recursos do sistema. Ele implementa a lógica de autenticação, verificando as credenciais dos usuários e concedendo ou negando acesso com base nelas.
* ServidorAPI: Responsável por fornecer uma API (Interface de Programação de Aplicativos) para comunicação entre diferentes partes do sistema ou com sistemas externos. Ele define os endpoints e métodos que podem ser acessados ​​por outros módulos ou aplicativos.

# Sistema de Suporte:

* GerenciadorUsuarios: Este módulo lida com as operações relacionadas aos usuários do sistema, como criar, modificar e excluir contas de usuário. Ele gerencia os dados dos usuários e fornece funcionalidades relacionadas à administração de contas.
* GerenciadorModelos3D: Responsável por gerenciar os modelos 3D usados ​​pelo sistema. Ele pode incluir operações como carregar, salvar, modificar e visualizar modelos 3D, fornecendo uma interface para trabalhar com esses recursos.
* ServiçoArmazenamentoArquivos: Este módulo cuida do armazenamento e recuperação de arquivos usados ​​pelo sistema. Ele pode envolver o gerenciamento de arquivos de diferentes tipos e tamanhos, garantindo sua integridade e disponibilidade quando necessário.

# Database:

* SGBD: O SGBD (Sistema de Gerenciamento de Banco de Dados) é o módulo responsável por interagir com o banco de dados subjacente. Ele executa operações como consultar, inserir, atualizar e excluir dados no banco de dados, garantindo a integridade e segurança dos dados armazenados.