
#1. Manter Projeto

##1.1 Breve Descrição

Este caso de uso permite ao administrador manter projetos dentro da aplicação, podendo criar, editar, visualizar e excluir um projeto.

##1.2. Fluxo de Eventos
###1.2.1 Fluxo Básico

1 - O administrador seleciona a opção de criar projeto; 

2 - O administrador preenche os campos necessários para o cadastro; 

3 - O administrador submete o projeto;

4 - O sistema exibe uma mensagem de confirmação;

5 - O caso de uso é encerrado.

###1.2.2 Fluxos Alternativos

####1.2.2.1 Editar Projeto

1 - O administrador seleciona um projeto e escolhe a opção editar projeto.

2 - Estende o caso de uso ‘Visualizar Projeto’;

3 - O sistema exibe as opções de edição que o processo possui;

4 - O administrador seleciona a opção de ‘adição de atividade’;

5 - O sistema apresenta um formulário com informações a serem preenchidas para adição de uma nova atividade;

6 - O administrador preenche todas as informações necessárias e submete o formulário;

7 - O sistema informa que a edição foi realizada com sucesso;
8 - O caso de uso é encerrado. 

####1.2.2.2 Deletar Projeto

1 - No passo 5 do Fluxo Alterntivo 1 (FA1), o administrador seleciona a opção de deleção de atividades;

2 - O sistema exibe as atividades que podem ser excluídas;

3 - O administrador informa a atividade que deseja excluir;

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão da atividade;

6 - O caso de uso é encerrado.

##1.3. Fluxos de Exceção

###1.3.1 Mensagem de Erro

1. Se algum campo não for preenchido de acordo com as regras de negócio, no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##1.4. Condições Prévias

###1.4.1 Estar Logado

É necessário que o ator esteja logado.

###1.4.2 Ser Usuário do Projeto

É necessário que o ator seja um usuário escolhido pelo Admnistrador.
 
##1.5. Condições Posteriores

###1.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

##1.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#2. Manter Atividade
##2.1 Breve Descrição

Este caso de uso permite ao administrador manter atividades dentro da aplicação, podendo criar, editar, visualizar e excluir uma atividade.

##2.2 Fluxo de Eventos
###2.2.1 Fluxo Básico

1 - O administrador seleciona o projeto desejado.

2 - O administrador seleciona a opção de criar atividade; 

3 - O administrador preenche os campos necessários para o cadastro; 

4 - O administrador submete a atividade;

5 - O sistema exibe uma mensagem de confirmação;

6 - O caso de uso é encerrado.

###2.2.2  Fluxos Alternativos

####2.2.2.1 Editar atividade

1 - No passo 1 do fluxo básico, o administrador seleciona a atividade desejada .

2 - Estende o caso de uso ‘Visualizar Processo’;

3 - O sistema exibe as opções de edição que a atividade possui;

4 - O administrador efetua a edição desejada;

5 - O sistema apresenta um formulário com informações a serem preenchidas para edição de uma atividade;

6 - O administrador preenche todas as informações necessárias e submete o formulário;

7 - O sistema informa que a edição foi realizada com sucesso;

8 - O caso de uso é encerrado. 

####2.2.2.2 Deletar atividade

1 - No passo 3 do Fluxo Alterntivo 1 (FA1), o administrador seleciona a opção de deleção de atividades;

2 - O sistema exibe as atividades que podem ser excluídas;

3 - O administrador informa a atividade que deseja excluir;

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão da atividade;

6 - O caso de uso é encerrado.

##2.3.  Fluxo de Exceção

###2.3.1 Mensagem de Erro

1. Se algum campo não for preenchido de acordo com as regras de negócio, no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;

2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##2.4. Condições Prévias

###2.4.1. Estar  Logado

O ator deve estar logado.

###2.4.2 Ser Administrador

O ator deve ser um Administrador.

##2.5. Condições Posteriores

###2.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##2.6. Observações

O administrador pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#3. Visualizar Processo
##3.1 Breve Descrição

Este caso define a permissão de que o usuário do tipo funcionário deve conseguir visualizar o processo por inteiro em forma de um fluxograma, facilitando assim o entendimento e dando uma visão geral do processo. 

##3.2 Fluxo de Eventos
###3.2.1 Fluxo Básico

1 - O funcionário seleciona o projeto desejado; 

2 - O sistema exibe os detalhes do processo que ele visualizou;

3 - O sistema exibe as atividades do processo;

4 - O caso de uso é encerrado. 

###3.2.2  Fluxos Alternativos

####3.2.2.1 Exibir atividade

1 - No passo 3 do fluxo básico o usuário seleciona uma atividade a ser exibida.

2 - O sistema mostra as informações referentes à atividade.

3 - Estende o caso de uso Manter Feedbacks.

4 - O caso de uso é encerrado.

##3.3.  Fluxo de Exceção

Não há.

##3.4. Condições Prévias

###3.4.1. Estar  Logado

O ator deve estar logado.

###3.4.2 Ser Usuário

O ator deve ser um Usuário.

###3.4.3 Haver Projetos Cadastrados

Deve haver projetos previamente cadastrados.

##3.5. Condições Posteriores

Não há

#4. Manter Login

##4.1 Breve Descrição

Este caso tem como objetivo validar o login e a senha do ator.

##4.2. Fluxo de Eventos
###4.2.1 Fluxo Básico

1. O sistema disponibiliza tela para o ator informar os dados do login.

2. O ator informa os dados de entrada.

3. O ator seleciona a opção “Entrar”.

4. O sistema valida os dados informados. 

5. O sistema processa as informações do ator. 

6. O sistema exibe a tela inicial do sistema.

7. O caso de uso é encerrado

###4.2.2 Fluxos Alternativos

####4.2.2.1 Esqueceu senha

1. O ator seleciona a opção “Clique Aqui”.

2. O sistema disponibiliza tela para o ator informar os dados para recuperar senha.

3. O ator informa os dados de entrada.

4. O ator seleciona a opção “Enviar”.

5. O sistema envia e-mail para o usuário com a nova senha.

6. O sistema exibe mensagem de confirmação do envio.

7. O caso de uso é encerrado.

##4.3. Fluxos de Exceção

###4.3.1 Mensagem de Erro

1. Se algum campo não for preenchido de acordo com as regras de negócio, no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##4.4. Condições Prévias

Não há.
 
##4.5. Condições Posteriores

###4.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

###4.5.2 Usufruto do Sistema

Após executado este caso de uso, o ator poderá usufruir das suas permissões no sistema.

##4.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#5. Manter Portfólio

##5.1 Breve Descrição

Este caso tem como objetivo criar portfólios a partir de projetos criados.
##5.2. Fluxo de Eventos
###5.2.1 Fluxo Básico

1 - O Administrador seleciona a opção "Criar Portfólios" 

2 - O Sistema mostra os projetos criados por este Administrador.

3 - O Administrador seleciona os projetos desejados

4 - O Administrador seleciona a opção "Adicionar". 

5 - O sistema processa as informações. 

6 - O sistema cria o Portfólio com os projetos selecionaodos.

7 - O caso de uso é encerrado

###5.2.2 Fluxos Alternativos

###5.2.2.1 Editar Portfólios

1 - O administrador seleciona o potfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O administrador efetua a edição desejada;

4 - O administrador o formulário;

5 - O sistema informa que a edição foi realizada com sucesso;

6 - O caso de uso é encerrado. 

####5.2.2.2 Deletar Portfólios

1. O ator seleciona o portfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O ator seleciona a opção "Deletar".

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão do potfólio;

6 - O caso de uso é encerrado.

##5.3. Fluxos de Exceção

###5.3.1 Cancelamento de Deleção

1 - No passo 4 do fluxo alternativo "Deletar Portfólio", o administrador cancela a deleção do portfólio.
		
2 - O sistema informa ao administrador que o portfólio não pode ser deletado.

3- O fluxo retorna ao passo 2 do fluxo alternativo "Deletar Portfólio".

##5.4. Condições Prévias

###5.4.1 Haver Projetos Previamente Cadastrados

Para a criação de um novo portfólio, é necessário que haja projetos previamente cadastrados.
 
###5.4.2 É necessário ser administrador do projeto

Para criar um portfólio de projetos, é necessário ser admnistrador dos projetos.

##5.5. Condições Posteriores

###5.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##5.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.
