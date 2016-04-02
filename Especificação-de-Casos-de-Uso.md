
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

3 - O sistema exibe as opções de edição que o projeto possui;

4 - O administrador seleciona a opção de "Adicionar Projeto";

5 - O sistema apresenta um formulário com informações a serem preenchidas para adição de um novo projeto;

6 - O administrador preenche todas as informações necessárias e submete o formulário;

7 - O sistema informa que a edição foi realizada com sucesso;

8 - O caso de uso é encerrado. 

####1.2.2.2 Deletar Projeto

1 - No passo 5 do Fluxo Alterntivo 1, o administrador seleciona a opção de deleção de projeto;

2 - O sistema exibe os projeto que podem ser excluídos;

3 - O administrador informa o projeto que deseja excluir;

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão do projeto;

6 - O caso de uso é encerrado.

##1.3. Fluxos de Exceção

###1.3.1 Mensagem de Erro

1 - Se algum campo não for preenchido de acordo com as regras de negócio, no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;
		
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

2 - Estende o caso de uso "Visualizar Processo";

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

3 - O caso de uso é encerrado.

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

6 - O sistema cria o Portfólio com os projetos selecionados.

7 - O caso de uso é encerrado

###5.2.2 Fluxos Alternativos

###5.2.2.1 Editar Portfólios

1 - O administrador seleciona o potfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O administrador efetua a edição desejada;

4 - O administrador envia o formulário;

5 - O sistema informa que a edição foi realizada com sucesso;

6 - O caso de uso é encerrado. 

####5.2.2.2 Deletar Portfólios

1. O ator seleciona o portfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O ator seleciona a opção "Deletar".

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O administrador confirma a exclusão do portfólio;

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

#6. Manter Feedback de Atividade

##6.1 Breve Descrição

Este caso tem como objetivo criar feedbacks a partir de atividades criadas por outros usuários.

##6.2. Fluxo de Eventos
###6.2.1 Fluxo Básico

1 - O Usuário seleciona o projeto desejado.

2 - O Sistema mostra o processo referente ao projeto.

3 - O Usuário seleciona a atividade desejada.

4 - O Sistema mostra uma tela com campo de digitação para o feedback. 

5 - O usuário digita o feedback e clica em "enviar". 

6 - O sistema processa as informações.

7 - O Sistema gera uma mensagem se sucesso.

8 - O sistema retorna à tela da atividade com o respectivo feedback salvo.
 
9 - O caso de uso é encerrado

###6.2.2 Fluxos Alternativos

###6.2.2.1 Editar Feedbacks de atividades

1 - A partir do passo 3 do fluxo básico, o usuário seleciona o feedback desejado.

2 - O sistema exibe as opções de edição que o feedback possui;

3 - O usuário efetua a edição desejada;

4 - O usuário envia o formulário;

5 - O sistema informa que a edição foi realizada com sucesso;

6 - O caso de uso é encerrado. 

####6.2.2.2 Deletar Feedbacks

1 - A partir do passo 3 do fluxo básico, o usuário seleciona o feedback desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O ator seleciona a opção "Deletar".

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O usuário confirma a exclusão do feedback;

6 - O caso de uso é encerrado.

##6.3. Fluxos de Exceção

###6.3.1 Cancelamento de Deleção

1 - No passo 4 do fluxo alternativo "Deletar Portfólio", o administrador cancela a deleção do feedback.
		
2 - O sistema informa ao administrador que o feedback não pode ser deletado.

3- O fluxo retorna ao passo 2 do fluxo alternativo "Deletar Feedback".

##6.4. Condições Prévias

###6.4.1 Alterações de feedbacks só podem ser feitas por seus autores.

Para a edição de um feedback, é necessário ser o autor do mesmo.
 
###6.4.2 Deleções de feedbacks só podem ser feitas por seus autores. 

Para ser possível deletar um feedback, é necessário ser o autor do mesmo

##6.5. Condições Posteriores

###6.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##6.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.


#7. Adicionar Usuários

##7.1 Breve Descrição

Este caso tem como objetivo adicionar usuários à um determinado projeto.

##7.2. Fluxo de Eventos
###7.2.1 Fluxo Básico

1 - O Administrador seleciona o projeto desejado.

2 - O Sistema mostra o processo referente ao projeto.

3 - O Usuário seleciona a opção "Adicionar Usuários".

4 - O Usuário seleciona os usuários desejados.

5 - O usuário selecionar a opção "Concluir". 

6 - O sistema processa as informações.

7 - O Sistema gera uma mensagem se sucesso.

8 - O sistema retorna à tela da processo com os usuários adicionados.

9 - O sistema envia um e-mail aos usuários que foram adicionados ao projeto.
 
10 - O caso de uso é encerrado

###7.2.2 Fluxos Alternativos

####7.2.2.1 Deletar Usuários

1 - A partir do passo 1 do fluxo básico, o usuário seleciona o usuário desejado.

2 - O sistema exibe as opção de "Deletar"

3 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

4 - O usuário confirma a exclusão do usuário;

5 - O caso de uso é encerrado.

##7.3. Fluxos de Exceção

###7.3.1 Cancelamento de Deleção

1 - No passo 3 do fluxo alternativo "Deletar Usuário", o administrador cancela a deleção do mesmo.
		
2 - O sistema informa ao administrador que o usuário não pode ser deletado.

3- O fluxo retorna ao passo 2 do fluxo alternativo "Deletar Usuário".

##7.4. Condições Prévias

###7.4.1 Somente Administradores podem adicionar usuários.

É necessário ser um administrador para adicionar usuários à projetos.
 
###7.4.2 Somente Administradores podem deletar usuários.

É necessário ser um administrador para deletar usuários de projetos.

##7.5. Condições Posteriores

###7.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##7.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#8. Visualizar Cronograma

##8.1 Breve Descrição

Este caso de uso tem como objetivo permitir que o usuário visualize o cronograma referente à uma projeto.

##8.2. Fluxo de Eventos
###8.2.1 Fluxo Básico

1 - O Usuário seleciona o projeto desejado.

2 - O Sistema mostra o processo referente ao projeto.

3 - O Usuário seleciona a opção "Cronograma".

4 - O Sistema gera a tela de cronograma com as datas já estipuladas.
 
5 - O caso de uso é encerrado

###8.2.2 Fluxos Alternativos

####8.2.2.1 Alterar Data de Cronograma

1 - A partir do passo 3 do fluxo alternativo "Editar Atividade" do caso de uso "Manter Atividade", o usuário seleciona a edição desejada.

2 - O sistema exibe as opção de edição.

3 - O usuário efetua as edições desejadas e seleciona a opção "Enviar".

4 - O sistema processa as informações;

5 - O Sistema retorna a tela do processo com as datas alteradas.

6 - O caso de uso é encerrado.

##8.3. Fluxos de Exceção

Não há.

##8.4. Condições Prévias

###8.4.1 É necessário haver projetos previamente cadastrados.

É necessário que haja processos previamente cadastrados para que seja possível visualizar o respectivo cronograma.

##8.5. Condições Posteriores

###8.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##8.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.


#9. Designar Atividades a Usuários

##9.1 Breve Descrição

Este caso de uso permite ao administrador designar atividades à usuários específicos.

##9.2. Fluxo de Eventos
###9.2.1 Fluxo Básico

1 - O administrador seleciona o projeto desejado; 

2 - O administrador a atividade do processo para qual deseja desginar algum usuário; 

3 - O administrador seleciona a opção "Adicionar Usuário";

4 - O sistema exibe a tela com os usuários pertencentes ao projeto;

5 - O Administrador seleciona os usuários que deseja.

6 - O Administrador seleciona a opção "Concluir".

7 - O sistema processa as informações.

8 - O sistema retorna uma mensagem de sucesso.

9 - O sistema retorna à tela do processo.

10 - O caso de uso é encerrado. 

###9.2.2 Fluxos Alternativos

####9.2.2.1 Deletar Usuário Designado 

1 - A partir do passo 1 do Fluxo Básico, o Administrador seleciona a opção "Retirar Usuário";

2 - O sistema mostra a tela de usuários desginados para a atividade selecionada;

3 - O Administrador seleciona os usuários que deseja deletar;

4 - O administrador seleciona a opção de "Concluir";

5 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

6 -  O administrador confirma a exclusão do projeto;

7 - O caso de uso é encerrado.

##9.3. Fluxos de Exceção

Não há

##9.4. Condições Prévias

###9.4.1 Ser Administrador

É necessário que o ator seja administrador do projeto parar designar usuários para as atividades.

###9.4.2 Ser Usuário do Projeto

É necessário que o ator seja um usuário pertencente ao projeto para ser designado a uma atividade.
 
##9.5. Condições Posteriores

###9.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

#10. Marcar Usuários Em Feedbacks

##10.1 Breve Descrição

Este caso de uso permite ao usuário marcar qualquer usuário pertencente ao projeto em feedbacks.
##10.2. Fluxo de Eventos
###10.2.1 Fluxo Básico

1 - A partir do passo 4 do fluxo básico do caso de uso "Manter feedback  de atividade", o usuário marca outro usuário ao digitar seu nome de login;

2 - O Usuário seleciona a opção "Enviar";

3 - O Sistema processa as informações;

4 - O sistema envia uma notificação ao usuário que foi marcado no feedback;

###10.2.2 Fluxos Alternativos

Não há.

##10.3. Fluxos de Exceção

Não há.

##10.4. Condições Prévias

###10.4.1 Estar Logado

É necessário que o ator esteja logado.

###10.4.2 Ser Usuário do Projeto

É necessário que o usuário a marcar e a ser marcado sejam usuários escolhido pelo Admnistrador. 
##10.5. Condições Posteriores

###10.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

##10.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.


#11. Fazer Upload de Arquivos

##11.1 Breve Descrição

Este caso de uso permite ao usuário fazer uploads de arquivos em atividades já existentes.

##11.2. Fluxo de Eventos
###11.2.1 Fluxo Básico

1 - O Usuário seleciona o projeto desejado;

2 - O Usuário seleciona a atividade do processo que deseja anexar arquivo;

3 - O Sistema mostra uma caixa de Upload de Arquivos;

4 - O usuário seleciona o arquivo que deseja anexar;

5 - O usuário seleciona a opção "Anexar";

6 - O Usuário selecionar a opção "Salvar";

7 - O sistema processa as informações;

8 - O sistema retorna para a tela de processos com o anexo inserido à atividade;

9 - O caso de uso se encerra;

###11.2.2 Fluxos Alternativos

Não há

##11.3. Fluxos de Exceção

###11.3.1 Tamanho ultrapassado

1 - O sistema retornará uma mensagem de erro notificando que o tamanho do arquivo nao foi suportado. 

##11.4. Condições Prévias

###11.4.1 Estar Logado

É necessário que o ator esteja logado.

###11.4.2 Ser Usuário do Projeto

É necessário que o usuário seja participantes do projeto à qual a atividade pertence. 

##11.5. Condições Posteriores

###11.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

#12. Finalizar Atividade
##12.1 Breve Descrição

Este caso de uso permite ao administrador finalizar a atividade que for concluída.

##12.2. Fluxo de Eventos
###12.2.1 Fluxo Básico

1 - O administrador seleciona o projeto desejado; 

2 - O administrador seleciona a atividade desejada; 

3 - O administrador seleciona a opção "Finalizar";

4 - O sistema envia uma mensagem de confirmação, com as opções de confirmar ou recusar a operação;

5 - O administrador seleciona a opção de confirmar;

6 - O sistema finaliza a atividade do processo;

7 - O sistema envia uma mensagem de confirmação de finalização de atividade;

8 - O caso de uso é encerrado.

###12.2.2 Fluxos Alternativos

####12.2.2.1 Negação da Mensagem de Confirmação 

1 - A partir do passo 4 do fluxo básico, o administrador selecionar a opção de "Não Finalizar";

2 - O sistema aborta o caso de uso;

3 - O caso de uso se encerra;

##12.3. Fluxos de Exceção

###12.3.1 Mensagem de Erro

1 - Se a atividade não puder ser finalizada, o sistema enviará uma mensagem de erro;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##12.4. Condições Prévias

###12.4.1 Estar Logado

É necessário que o ator esteja logado.

###12.4.2 Ser Administrador do Projeto

É necessário que o ator seja administrador do projeto.
 
##12.5. Condições Posteriores

###12.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

##12.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#13. Finalizar Atividade
##13.1 Breve Descrição

Este caso de uso permite ao administrador finalizar a atividade que for concluída.

##13.2. Fluxo de Eventos
###13.2.1 Fluxo Básico

1 - O administrador seleciona o projeto desejado; 

2 - O administrador seleciona a atividade desejada; 

3 - O administrador seleciona a opção "Finalizar";

4 - O sistema envia uma mensagem de confirmação, com as opções de confirmar ou recusar a operação;

5 - O administrador seleciona a opção de confirmar;

6 - O sistema finaliza a atividade do processo;

7 - O sistema envia uma mensagem de confirmação de finalização de atividade;

8 - O caso de uso é encerrado.

###13.2.2 Fluxos Alternativos

####13.2.2.1 Negação da Mensagem de Confirmação 

1 - A partir do passo 4 do fluxo básico, o administrador selecionar a opção de "Não Finalizar";

2 - O sistema aborta o caso de uso;

3 - O caso de uso se encerra;

##13.3. Fluxos de Exceção

###13.3.1 Mensagem de Erro

1 - Se a atividade não puder ser finalizada, o sistema enviará uma mensagem de erro;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##13.4. Condições Prévias

###13.4.1 Estar Logado

É necessário que o ator esteja logado.

###13.4.2 Ser Administrador do Projeto

É necessário que o ator seja administrador do projeto.
 
##13.5. Condições Posteriores

###13.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

##13.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.