![](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/Caso%20de%20Uso.png)


#1. Manter Projeto

##1.1 Breve Descrição

Este caso de uso permite ao dono manter projetos dentro da aplicação, sendo assim possível criar, editar, visualizar e excluir um projeto de sua autoria.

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

#2. Manter Processo
##2.1 Breve Descrição

Este caso de uso permite ao dono manter processos dentro da aplicação, sendo assim possível criar, editar, visualizar e excluir um processo de sua autoria.

##2.2. Fluxo de Eventos
###2.2.1 Fluxo Básico

1 - O dono seleciona a opção de criar processo; 

2 - O dono preenche os campos necessários para o cadastro de acordo com a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio); 

3 - O dono submete o processo;

4 - O sistema exibe uma mensagem de confirmação;

5 - O caso de uso é encerrado.

###2.2.2 Fluxos Alternativos

####2.2.2.1 Editar Processo

1 - O dono seleciona um processo e escolhe a opção editar projeto.

4 - O sistema apresenta um formulário com informações a serem preenchidas para edição do processo em questão;

5 - O dono preenche todas as informações necessárias referente a [RNX](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio) e a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio); ***Criar uma regra de negócio X falando que o dono pode atribuir outros donos para portfólio, projeto e processo.

6 - O sistema informa que a edição foi realizada com sucesso;

7 - O caso de uso é encerrado. 

####2.2.2.2 Deletar Processo

1 - O usuário seleciona o processo que deseja excluir;

2 - O usuário precisa ser identificado como dono do processo de acordo com a [RN06](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

3 - O dono seleciona a opção de deleção;

4 - O sistema exibe uma mensagem perguntando se o dono têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O dono confirma a exclusão do processo;

6 - O caso de uso é encerrado.

##2.3. Fluxos de Exceção

###2.3.1 Mensagem de Erro

1 - Se algum campo não for preenchido de acordo com as regras de negócio, caso haja algum erro na autenticação relacionado aos dados informados;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna aonde parou.

##2.4. Condições Prévias

###2.4.1 Estar Logado

É necessário que o ator esteja logado.

###2.4.2 Ser Dono do Processo

É necessário que o ator seja um dono do processo para realizar sua edição.
 
##2.5. Condições Posteriores

###2.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso

##2.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#3. Criar Atividade

##3.1 Breve Descrição

Este caso de uso permite ao dono de um projeto criar uma atividade referente ao mesmo.

##3.2. Fluxo de Eventos
###3.2.1 Fluxo Básico

1 - O dono inicia o processo de criação estando no processo onde deseja criar a atividade.

2 - O dono seleciona a opção de criar uma atividade;

3 - O sistema pede as informações das atividades de acordo com a [RN4](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio) e a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio) ** Criar uma RNX com os campos de criação de atividades.

4 - O dono preenche as informações desejadas.

5 - O sistema cira a atividade.

6 - O caso de uso é encerrado

###3.2.2 Fluxos Alternativos

Não há.

##3.3. Fluxos de Exceção

Não há.

##3.4. Condições Prévias

###3.4.1 Existencia de processo

No mínimo um processo deve existir para que o dono possa visualizar-lo e criar a atividade para o mesmo.

##3.5. Condições Posteriores

###3.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

#4. Editar Atividade

##4.1 Breve Descrição

Este caso de uso permite ao dono ou um usuário designado para a atividade a editar a mesma de acordo com as suas devidas permissões.

##4.2. Fluxo de Eventos
###4.2.1 Fluxo Básico

1 - O usuário visualiza a atividade a qual deseja editar.

2 - O usuário seleciona a opção de editar a atividade.

3 - O sistema retorna as opções de edição.

4 - O usuário edita as informações da atividade de acordo com a [RN4](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio) e a [RN5](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

5 - O sistema pergunta se o usuário tem certeza da edição.

4 - O usuário confirma a edição.

6 - O caso de uso é encerrado

###4.2.2 Fluxos Alternativos

Não há.

##4.3. Fluxos de Exceção

Não há.

##4.4. Condições Prévias

###4.4.1 Existencia de atividade

Uma atividade precisa existir para ser editada.

##4.5. Condições Posteriores

###4.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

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

#9. Gerar Cronograma Pessoal

##9.1 Breve Descrição

Este caso de uso permite usuário do sistema gerar um cronograma com todas as atividades relacionadas a ele.

##9.2. Fluxo de Eventos
###9.2.1 Fluxo Básico

1 - O usuário inicia o processo de gerar cronograma pessoal selecionando a devida opção.

2 - O sistema analisa as atividades relacionadas ao usuário;

3 - O sistema retorna um cronograma completo com todas as atividades relacionadas ao usuário, com suas respectivas datas de início e data de fim.

4 - O usuário tem controle de todas as atividades que precisam ser feitas.

5 - O caso de uso é encerrado

###9.2.2 Fluxos Alternativos

Não há.

##9.3. Fluxos de Exceção

Não há.

##9.4. Condições Prévias

###9.4.1 Atividades designadas

O usuário precisa possuir atividades designadas a ele.

#10. Gerar Cronograma de Processo

##10.1 Breve Descrição

Este caso de uso permite ao usuário visualizar um cronograma completo de um determinado processo.
##10.2. Fluxo de Eventos
###10.2.1 Fluxo Básico

1 - O usuário inicia o processo de gerar cronograma de processo, selecionando um processo existente.

2 - O usuário seleciona a opção de gerar cronograma do processo em questão.

3 - O sistema analisa as atividades relacionadas ao processo;

3 - O sistema retorna um cronograma completo com todas as atividades relacionadas ao processo, com suas respectivas datas de início, data de fim e responsáveis.

4 - O usuário tem controle de todas as atividades que precisam ser feitas naquele determinado processo.

5 - O caso de uso é encerrado

###10.2.2 Fluxos Alternativos

Não há.

##10.3. Fluxos de Exceção

Não há.

##10.4. Condições Prévias

###10.4.1 Existencia de processo

É necessário que pelo menos um processo exista para que o usuário possa seleciona-lo.

##10.5. Condições Posteriores

##10.6. Observações