Diagrama de Componentes: 


![diagrama_componente](https://github.com/amandaskywalker/CoutureCanvas/assets/54778522/5097f7c0-e13f-4c30-893a-cc716dc2c050)



## Descrição dos componentes do diagrama:

* Interface Gráfica (UI): Fornece a interface visual com a qual os usuários (designers e clientes) interagem. É onde os usuários podem criar, visualizar e manipular modelos 3D, acessar suas contas e utilizar as ferramentas de design.
* Servidor de API: Atua como intermediário entre a interface gráfica e os demais componentes do sistema. Processa requisições, executa a lógica de negócios e comunica-se com outros serviços e bancos de dados.
* Autenticador: Gerencia a autenticação de usuários, garantindo que apenas usuários autorizados possam acessar determinadas partes do sistema. Valida credenciais de login e mantém sessões de usuário.
* Gerenciador de Modelos 3D: Facilita a criação, edição e armazenamento de modelos 3D. Fornece ferramentas para designers manipularem os modelos e armazena informações sobre os modelos criados.
* Serviço de Armazenamento de Arquivos: Armazena os arquivos relacionados aos modelos 3D, incluindo texturas, materiais e outros recursos utilizados nos projetos.
* Gerenciador de Usuários: Gerencia as informações de perfil, preferências e permissões dos usuários. Permite que os administradores atualizem as informações dos usuários e que os usuários modifiquem seus perfis.



## O diagrama foi pensado da seguinte forma:

1.  Interface Gráfica (UI) e Servidor de API:

* A interface gráfica envia requisições ao servidor de API para operações como login, recuperação de modelos, atualizações de perfil, etc.
* O servidor de API retorna os dados necessários para serem exibidos na interface gráfica.

2. Servidor de API e Gerenciador de Modelos 3D:

* O servidor de API envia comandos ao gerenciador de modelos 3D para criar, editar e deletar modelos.
* O gerenciador de modelos 3D retorna informações sobre os modelos para o servidor de API.

3. Gerenciador de Modelos 3D ↔ Serviço de Armazenamento de Arquivos:

* O gerenciador de modelos 3D armazena e recupera arquivos de modelos 3D do serviço de armazenamento de arquivos.
* O serviço de armazenamento de arquivos armazena os arquivos fisicamente e retorna o caminho ou os dados do arquivo quando solicitado.

4. Servidor de API e Gerenciador de Usuários:

* O servidor de API consulta e atualiza informações de perfil de usuário no gerenciador de usuários.
* O gerenciador de usuários mantém um banco de dados de informações de usuários e responde às requisições do servidor de API.

5. Autenticador e SGDB:

* O autenticador consulta e valida credenciais de login diretamente no SGDB.
* O SGDB armazena e retorna informações de autenticação, como senhas e tokens de sessão.