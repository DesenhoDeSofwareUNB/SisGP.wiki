Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 23/03/2016 | 1.0    | Criação     | Anna   |
| 23/04/2016 | 1.1    | Refinamento com o novo modelo de caso de uso com suas novas respectivas descrições | Marco  |

![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Caso%20de%20Uso.png)



#1. Manter Projeto

##1.1 Breve Descrição

Este caso de uso permite ao dono manter projetos dentro da aplicação, sendo assim possível criar, editar, visualizar e excluir um projeto de sua autoria.

##1.2. Fluxo de Eventos
###1.2.1 Fluxo Básico

1 - O usuário seleciona a opção de criar projeto; 

2 - O sistema retorna o formulário de criação de acordo com a [RNX](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

3 - O usuário preenche os campos necessários para o cadastro de acordo com a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

4 - O usuário submete o projeto;

5 - O caso de uso é encerrado.

###1.2.2 Fluxos Alternativos

####1.2.2.1 Editar Projeto

1 - O dono seleciona um projeto e escolhe a opção editar projeto.

3 - O sistema exibe as opções de edição que o projeto possui;

4 - O dono preenche todas as informações necessárias e submete o formulário seguindo a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio);

5 - O caso de uso é encerrado. 

####1.2.2.2 Deletar Projeto

1 - O dono pede para visualizar os projetos existentes.

2 - O sistema exibe os projeto que podem ser excluídos

3 - O dono informa o projeto que deseja excluir seguindo a [RN06](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O dono confirma a exclusão do projeto;

6 - O caso de uso é encerrado.

##1.3. Fluxos de Exceção

###1.3.1 Mensagem de Erro

1 - Se algum campo não for preenchido de acordo com , no passo 3 do Fluxo Básico, caso haja algum erro na autenticação relacionado aos dados informados;
		
2 -O sistema informa o erro ao ator. 

3- O fluxo retorna ao passo 2 do fluxo básico.

##1.4. Condições Prévias

Não há.
 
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

1 - O usuário seleciona a opção de criar processo; 

2 - O usuário preenche os campos necessários para o cadastro de acordo com a [RN10](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio); 

3 - O usuário submete o processo;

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

1 - O dono seleciona o processo que deseja excluir;

2 - O dono precisa ser identificado como dono do processo de acordo com a [RN06](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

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

4 - O usuário edita as informações da atividade de acordo com a [RN4](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio), a [RN5](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio) e a [RN13](https://github.com/joao-henrique/SisGP/wiki/Regras-de-Negócio)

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

#5. Excluir atividade

##5.1 Breve Descrição

Este caso de uso permite ao dono excluir uma atividade de um processo.

##4.2. Fluxo de Eventos
###4.2.1 Fluxo Básico

1 - O dono seleciona o processo ao qual deseja excluir uma atividade.

2 - O sistema retomar o processo com todas as atividades pertencentes ao mesmo.

3 - O dono seleciona a atividade ao qual deseja excluir.

4 - O sistema pergunta se ele tem certeza de que deseja excluir a atividade

5 - O dono confirma a deleção

6 - O caso de uso é encerrado

###5.2.2 Fluxos Alternativos

Não há.

##5.3. Fluxos de Exceção

Não há.

##5.4. Condições Prévias

###5.4.1 Existencia de atividade

Uma atividade precisa existir e ser visualizada para ser excluída.

##5.5. Condições Posteriores

###5.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

#6. Manter Portfólio

##6.1 Breve Descrição

Este caso tem como objetivo criar portfólios a partir de projetos criados.
##6.2. Fluxo de Eventos
###6.2.1 Fluxo Básico

1 - O usuário seleciona a opção "Criar Portfólios" 

2 - O Sistema mostra os projetos criados por este Administrador.

3 - O usuário seleciona os projetos desejados

4 - O usuário seleciona a opção "Adicionar". 

5 - O sistema processa as informações. 

6 - O sistema cria o Portfólio com os projetos selecionados.

7 - O caso de uso é encerrado

###6.2.2 Fluxos Alternativos

###6.2.2.1 Editar Portfólios

1 - O dono seleciona o potfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O dono efetua a edição desejada;

4 - O dono envia o formulário;

5 - O sistema informa que a edição foi realizada com sucesso;

6 - O caso de uso é encerrado. 

####6.2.2.2 Deletar Portfólios

1. O dono seleciona o portfólio desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O dono seleciona a opção "Deletar".

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O dono confirma a exclusão do portfólio;

6 - O caso de uso é encerrado.

##6.3. Fluxos de Exceção

###6.3.1 Cancelamento de Deleção

1 - No passo 4 do fluxo alternativo "Deletar Portfólio", o dono cancela a deleção do portfólio.
		
2 - O sistema informa ao dono que o portfólio não pode ser deletado.

3- O fluxo retorna ao passo 2 do fluxo alternativo "Deletar Portfólio".

##6.4. Condições Prévias

###6.4.1 Haver Projetos Previamente Cadastrados

Para a criação de um novo portfólio, é necessário que haja projetos previamente cadastrados.
 
###6.4.2 É necessário ser administrador do projeto

Para criar um portfólio de projetos, é necessário ser admnistrador dos projetos.

##6.5. Condições Posteriores

###6.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##6.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#7. Manter Feedback

##7.1 Breve Descrição

Este caso tem como objetivo criar feedbacks a partir de atividades criadas por outros usuários.

##7.2. Fluxo de Eventos
###7.2.1 Fluxo Básico

1 - O Usuário seleciona o processo desejado.

2 - O Sistema mostra o processo referente a seleção do usuário.

3 - O Usuário seleciona a atividade desejada.

4 - O caso de uso 10. Visualizar atividade é extendido. 

5 - O usuário digita o feedback e clica em "enviar". 

6 - O sistema processa as informações.

7 - O Sistema gera uma mensagem se sucesso.

8 - O sistema retorna à tela da atividade com o respectivo feedback salvo.
 
9 - O caso de uso é encerrado

###7.2.2 Fluxos Alternativos

###7.2.2.1 Editar Feedback

1 - A partir do passo 4 do fluxo básico, o usuário seleciona o feedback desejado.

2 - O sistema exibe as opções de edição que o feedback possui;

3 - O usuário efetua a edição desejada;

4 - O usuário envia o formulário;

5 - O sistema informa que a edição foi realizada com sucesso;

6 - O caso de uso é encerrado. 

####7.2.2.2 Deletar Feedback

1 - A partir do passo 4 do fluxo básico, o usuário seleciona o feedback desejado.

2 - O sistema exibe as opções de edição que o portfólio possui;

3 - O ator seleciona a opção "Deletar".

4 - O sistema exibe uma mensagem perguntando se o usuário têm certeza do que esta fazendo com opções de 
confirmar ou negar;

5 - O usuário confirma a exclusão do feedback;

6 - O caso de uso é encerrado.

##7.3. Fluxos de Exceção

###7.3.1 Cancelamento de Deleção

1 - No passo 4 do fluxo alternativo "Deletar Portfólio", o administrador cancela a deleção do feedback.
		
2 - O sistema informa ao administrador que o feedback não pode ser deletado.

3- O fluxo retorna ao passo 2 do fluxo alternativo "Deletar Feedback".

##7.4. Condições Prévias

###7.4.1 Alterações de feedbacks só podem ser feitas por seus autores.

Para a edição de um feedback, é necessário ser o autor do mesmo.
 
###7.4.2 Deleções de feedbacks só podem ser feitas por seus autores. 

Para ser possível deletar um feedback, é necessário ser o autor do mesmo

##7.5. Condições Posteriores

###7.5.1 Mensagem de Sucesso

Mensagem informando que a intenção foi realizada com sucesso.

##7.6. Observações

O usuário pode cancelar sua ação a qualquer momento finalizando o caso de uso.

#8. Gerar Cronograma Pessoal

##8.1 Breve Descrição

Este caso de uso permite usuário do sistema gerar um cronograma com todas as atividades relacionadas a ele.

##8.2. Fluxo de Eventos
###8.2.1 Fluxo Básico

1 - O usuário inicia o processo de gerar cronograma pessoal selecionando a devida opção.

2 - O sistema analisa as atividades relacionadas ao usuário;

3 - O sistema retorna um cronograma completo com todas as atividades relacionadas ao usuário, com suas respectivas datas de início e data de fim.

4 - O usuário tem controle de todas as atividades que precisam ser feitas.

5 - O caso de uso é encerrado

###8.2.2 Fluxos Alternativos

Não há.

##8.3. Fluxos de Exceção

Não há.

##8.4. Condições Prévias

###8.4.1 Atividades designadas

O usuário precisa possuir atividades designadas a ele.

#9. Gerar Cronograma de Processo

##9.1 Breve Descrição

Este caso de uso permite ao usuário visualizar um cronograma completo de um determinado processo.
##9.2. Fluxo de Eventos
###9.2.1 Fluxo Básico

1 - O usuário inicia o processo de gerar cronograma de processo, selecionando um processo existente.

2 - O usuário seleciona a opção de gerar cronograma do processo em questão.

3 - O sistema analisa as atividades relacionadas ao processo;

3 - O sistema retorna um cronograma completo com todas as atividades relacionadas ao processo, com suas respectivas datas de início, data de fim e responsáveis.

4 - O usuário tem controle de todas as atividades que precisam ser feitas naquele determinado processo.

5 - O caso de uso é encerrado

###9.2.2 Fluxos Alternativos

Não há.

##9.3. Fluxos de Exceção

Não há.

##9.4. Condições Prévias

###9.4.1 Existencia de processo

É necessário que pelo menos um processo exista para que o usuário possa seleciona-lo.

##9.5. Condições Posteriores

Não há.

##9.6. Observações

Não há.

#10. Visualizar Atividade

##10.1 Breve Descrição

Este caso de uso permite ao usuário participante de um projeto visualizar uma determinada atividade referente ao mesmo.

##10.2. Fluxo de Eventos
###10.2.1 Fluxo Básico

1 - O usuário estando no processo ao qual deseja uma atividade seleciona para visualizar todas as atividades;

2 - O sistema retorna uma lista de atividades;

3 - O usuário seleciona a atividade ao qual deseja visualizar;

4 - O sistema retorna a atividade mostrando todas as suas informações e feedbacks.

5 - O caso de uso é encerrado

###10.2.2 Fluxos Alternativos

Não há.

##10.3. Fluxos de Exceção

Não há.

##10.4. Condições Prévias

###10.4.1 Existencia de processo

É necessário que pelo menos um processo e uma atividade dentro do processo exista para que o usuário possa seleciona-la.

##10.5. Condições Posteriores

Não há.

##10.6. Observações

Não há.

##10.7. Pontos de extensão

###10.7.1 Realizar feedback

O caso de uso 7. Manter Feedback é um extensão do caso de uso.

***

** Para a realização de todos os casos de uso o usuário precisa estar logado no sistema