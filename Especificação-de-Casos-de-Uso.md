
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

#2. Visualizar Processo
##2.1 Breve Descrição

Este caso define a permissão de que o usuário do tipo funcionário deve conseguir visualizar o processo por inteiro em forma de um fluxograma, facilitando assim o entendimento e dando uma visão geral do processo. 

##2.2 Fluxo de Eventos
###2.2.1 Fluxo Básico

1 - O funcionário seleciona o projeto desejado; 

2 - O sistema exibe os detalhes do processo que ele visualizou;

3 - O sistema exibe as atividades do processo;

4 - O caso de uso é encerrado. 

###2.2.2  Fluxos Alternativos

####2.2.2.1 Exibir atividade

1 - No passo 3 do fluxo básico o usuário seleciona uma atividade a ser exibida.

2 - O sistema mostra as informações referentes à atividade.

3 - Estende o caso de uso Manter Feedbacks.

4 - O caso de uso é encerrado.

##2.3.  Fluxo de Exceção

Não há.

##2.4. Condições Prévias

###2.4.1. Estar  Logado

O ator deve estar logado.

###2.4.2 Ser Usuário

O ator deve ser um Usuário.

###2.4.3 Haver Projetos Cadastrados

Deve haver projetos previamente cadastrados.

##2.5. Condições Posteriores

Não há

