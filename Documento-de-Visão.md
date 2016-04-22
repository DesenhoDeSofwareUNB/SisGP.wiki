Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 23/03/2016 | 1.0    | Criação     | Rafael |
| 21/04/2016 | 1.1    | Refinamento | Rafael |

### 1. Introdução

###### 1.1 Finalidade

Este, apresentará as motivações que foram abordadas para que se possa desenvolver o projeto chamado de SisGP, levando em considerações os problemas que o produto resolverá e quais suas necessidades e principais características.

###### 1.2 Escopo
Tendo em vista a dificuldade de execução de projetos grandes, dificuldades no controle de equipes muito grandes, perda do controle do projeto tendo em vista prazo, custo e esforço, o SisGP trará uma proposta de solução através de uma plataforma web que será acessível também por dispositivos móveis.
Trata-se de um sistema gerenciador de processos, no qual o criador poderá adaptá-lo 100% para o seu contexto, utilizando de ferramentas presentes no produto que auxiliarão o seu máximo controle, como por exemplo aviso de deadlines, alerta de atividades pendentes, visibilidade da conclusão de atividades e processos, entre outros.

### 2. Posicionamento
###### 2.1 Oportunidade de Negócios
Apesar de possuir várias soluções, aplicações para o controle de processos, nenhuma oferece um controle tão genérico que pode-se adaptar tornando-se o mais específico para seu escopo. O SisGP viu a oportunidade de atuar no mercado de projetos, juntando muitas ferramentas em uma só.

###### 2.2 Descrição do Problema

**O problema de** Desorganização processual
**afeta** O projeto todo
**cujo impacto é** Aumento do custo do projeto
**uma boa solução seria** Processos bem definidos, com cronogramas e deadlines bem estipuladas e de fácil acesso por todos da equipe


###### 2.2 Sentença de Posição do Produto


**Para** Gerentes e integrantes de um projeto
**Que** Desejam ter maior controle sobre todos os processos
**O SGP** é uma aplicação web
**Que** Controla um ou mais projetos, processos e atividades criadas pelo gerente.
****Diferente de Bizagi, Trello
**Nosso produto** Cria o processo com datas, deadlines, responsáveis, e mostra uma visão de completude do projeto.


### 3. Descrições dos Envolvidos e dos Usuários

###### 3.1 Resumo dos Envolvidos

| Nome        | Descrição| Responsabilidade|
| ------------- |:-------------:| -----:|
| Professor      | Professora da Universidade de Brasília. | Responsável por transmitir conhecimentos e auxiliar no andamento do projeto. |
| Alunos     | Alunos de graduação do curso de Engenharia de Software da Universidade de Brasília, cursando a disciplina de desenho de software|   Desenvolver todo o projeto, com base em conhecimentos adquiridos no curso e na disciplina.|
| Monitores| São alunos monitores das disciplinas de desenho de software|Auxiliam as equipes a desenvolverem o projeto|


###### 3.2 Resumo dos Usuários

| Nome        | Descrição| Responsabilidade|
| ------------- |:-------------:| -----:|
| Gerentes| Principais usuários do sistema.|Administrar o sistema, criar atividades e cadastrar integrantes. |
| Integrantes|Usuários mais afetados pelo sistema.|Concluir atividades, fechar atividades, upload de arquivos|

###### 3.3 Perfil dos Envolvidos

####### 3.3.1 Alunos


**Representante**
Rafael Akiyoshi Holsbach
Marco Willian
João Henrique
Ana Larissa


**Descrição**
Desenvolvedores do do projeto

**Tipo**
Alunos da graduação do curso Engenharia de Software da disciplina desenho de software

**Responsabilidades**
-Desenvolver projeto
-Gerenciar projeto
-Desenvolver produto

**Envolvimento**
Alto


###### 3.3.2 Professor

**Representante**
Milene Serrano

**Descrição**
Auxiliar do projeto

**Tipo**
Professora da Universidade de Brasília da disciplina de desenho de software

**Responsabilidades**
Dar suporte e conhecimento à equipe durante o decorrer do projeto

**Envolvimento**
Alto



###### 3.3.31 Monitor

**Representante**
Phelipe Wener

**Descrição**
Monitores da disciplina de desenho de software

**Tipo**
Aluno da graduação do curso Engenharia de Software

**Responsabilidades**
Dar suporte à equipe durante o decorrer do projeto

**Envolvimento**
Médio

###### 3.4 Perfil dos Usuários

####### 3.4.1 Gerentes

**Representante**
Gerente de projeto

**Descrição**
Qualquer pessoa que deseja gerenciar um projeto, pode criá-lo e administrá-lo.

**Tipo**
Experiente em gerenciar projetos

**Responsabilidades**
Criar o processo ou o projeto

**Critérios de Sucesso**
Para tal sucesso, deve-se controlar bem o processo, e cumprir ao máximo as datas

**Envolvimento**
Baixo, pois como os próprios integrantes do time são gerentes, podemos nos tratar como clientes

**Produtos Liberados**
O usuário não produz nenhum produto, apenas contribui com conteúdos para plataforma.

**Comentários / Problemas**
Um possível problema que o SGP pode apresentar acontece quando um usuário não administra bem as datas das atividades


###### 3.5 Principais necessidades dos usuários
| Necessidade| Prioridade| Preocupações| Solução Atual| Solução Atual|
| ------------- |:-------------:|:-------------:|:-------------:| -----:|
|Gerenciar todo o processo de um projeto | Visibilidade do processo| Minimizar custo, mantendo o prazo|Várias ferramentas espalhadas para ter controle do processo.|Juntar várias ferramentas em uma só, para otimizar e aglutinar a organização, gerência e acompanhamento do processo, e seus fluxos de entrada e saída de artefatos.|

###### 3.6 Alternativas e Concorrências

**3.8.1 Bizagi**
Ferramente utilizada para criar um processo altamente adapado porém nada gerenciado ou acompanhado, se depender da equipe e não da ferramenta.

**3.8.2 Trello**
Ferramente utilizada para gerenciar atividades e micro-atividades porém sem visibilidade de um processo e nem visibilidade de conclusão.


### 4. Visão Geral do Produto

A proposta do SisGP é a confecção de uma aplicação web que viabilizará a criação e gerenciamento de qualquer processo por qualquer pessoa, até mesmo de cunho pessoal.


### 5. Recursos do Produto
| Recurso| Descrição|
| ------------- | -----:|
|Criação de Projetos e/ou processos| Permite um membro da aplicação já cadastrado, criar um projeto ou um processo, e com isso se tornará gerente destes.|
|Criação de Atividades e sub-ativiades|Ao abrir o processo, o usuário poderá populá-lo com Atividades e Sub-Atividades da maneira que desejar.|
|Permitir o upload de arquivos em atividades|Ao abrir uma atividade, o usuário poderá subir arquivos referentes àquela atividade.|
|Delegação de integrantes de um projeto ou processo|O criador do projeto ou processo poderá selecionar os membros que poderão participar como colaboradores destes, fazendo-os também gerentes se desejar.|
|Gerar cronograma do processo|Ao popular o processo com todas as suas atividades e respectivas datas, poderá gerar um cronograma automático com a descrição da atividade e suas datas |
|Receber avisos sobre o projeto|Quando as datas se aproximam, o sistema mandará um e-mail de aviso aos participantes responsáveis.|


### 6. Restrições

A aplicação será desenvolvida para as plataformas web, com o acesso de algumas funcionalidades também por dispositivos móveis, portanto bastará possuir acesso à internet.
O software será desenvolvido com linguagem Português Brasil, e inicialmente não há planejamento de se aplicar outras linguagens ao sistema.


### 7. Intervalos de Qualidade

A qualidade do produto se baseará em aplicação de métricas de software, e também em verificações e validações a cada iteração do projeto. As métricas que serão utilizadas serão mencionadas futuramente no projeto, mas é garantido um sistema íntegro e testado.