
#1. Manter Projeto

##1.1 Breve Descrição


##1.2. Fluxo de Eventos
###1.2.1 Fluxo Básico


###1.2.2 Fluxos Alternativos

####1.2.2.1 < Primeiro Fluxo Alternativo >

#####1.2.2.1.1 < Um Subfluxo Alternativo >



####1.2.2.2 < Segundo Fluxo Alternativo >


##1.3. Requisitos Especiais

###1.3.1 < Primeiro Requisito Especial >
 
##1.4. Condições Prévias

###1.4.1 < Condição Prévia Um >

##1.5. Condições Posteriores

###1.5.1 < Condição Posterior Um >
 

##1.6. Pontos de Extensão

###1.6.1 <Nome do Ponto de Extensão>


#2. Manter Processo

##2.1 Breve Descrição

Este caso de uso permite ao administrador manter processos dentro da aplicação, podendo criar, editar, visualizar e excluir um processo.

##2.2 Fluxo de Eventos
###2.2.1 Fluxo Básico

1 - O administrador seleciona a opção de criar processo; 

2 - O administrador preenche os campos necessários para o cadastro; 

3 - O administrador submete o processo;

4 - O sistema exibe uma mensagem de confirmação;

5 - O caso de uso é encerrado.

###2.2.2  Fluxos Alternativos

####2.2.2.1 Editar Processo

1 - No passo 1 do fluxo básico, o administrador selecione a opção editar processo.

2 - Estende o caso de uso ‘Visualizar Processo’;

3 - O administrador seleciona o processo que deseja editar;

4 - O sistema exibe as opções de edição que o processo possui;

5 - O administrador seleciona a opção de ‘adição de atividade’;

6 - O sistema apresenta um formulário com informações a serem preenchidas para adição de uma nova atividade;

7 - O administrador preenche todas as informações necessárias e submete o formulário;

8 - O sistema informa que a edição foi realizada com sucesso;

9 - O caso de uso é encerrado. 

####2.2.2.2 Deletar atividade

1 - No passo 5 do Fluxo Alterntivo 1 (FA1), o administrador seleciona a opção de deleção de atividades;

2 - O sistema exibe as atividades que podem ser excluídas;

3 - O administrador informa a atividade que deseja excluir;

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão da atividade;

6 - O caso de uso é encerrado.

####2.2.2.3 Editar atividade

1 - No passo 5 do Fluxo Alterntivo 1 (FA1), o administrador seleciona a opção de edição de atividades;

2 - O sistema exibe as atividades que podem ser editadas;

3 - O administrador informa a atividade que deseja editar;

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de confirmar ou negar;

5 - O administrador confirma a edição da atividade;

6 - O caso de uso é encerrado.

####2.2.2.4  Excluir Processo

1- No passo 1 do fluxo básico, o administrador selecione a opção excluir processo.

2 - Estende o caso de uso ‘Visualizar Processo’;

3 - O administrador seleciona o processo que deseja excluir;

5 - O sistema exibe uma mensagem perguntando se o usuário tem certeza do que está fazendo com opções de confirmar ou negar.

6 - O administrador confirma a exclusão do processo;

7 - O sistema informa que a exclusão foi realizada com sucesso;

8 - O caso de uso é encerrado. 

##2.3.  Fluxo de Exceção

###2.3.1 Mensagem de Erro

1. Se algum campo não for preenchido de acordo com as regras de negócio, no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;

2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##2.4. Condições Prévias

###2.4.1 < Condição Pŕeviva Um >

O ator deve estar com uma sessão inicializada.

###2.4.2 < Condição Prévia Dois >

O ator deve ser um Administrador.

##2.5. Condições Posteriores

###2.5.1 < Condição Posterior Um >

Mensagem informando que a intenção foi realizada com sucesso

##2.6. Observações

###2.6.1 <Nome do Ponto de Extensão>

O administrador pode cancelar sua ação a qualquer momento finalizando o caso de uso.


  