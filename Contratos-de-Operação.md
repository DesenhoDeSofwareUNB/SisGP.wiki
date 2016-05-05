Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 21/04/2016 | 1.0    | Criação     | João   |
| 04/05/2016 | 1.1    | Refinamento | Anna   |

#Contratos de Operações
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Diagramas%20de%20Sequencia/dono3.png)


![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Diagramas%20de%20Sequencia/usuario1.png)

##Descrição 

###**Operação:** cadastrarUsuário(nome,email,senha)

**Referências cruzadas:** Caso de Uso: Manter Usuário

**Pré-condições:** 

**Pós-condições:**
* Uma instância de Usuário foi criado.
* Uma instância de usuário poderá criar novos projetos, processos e portfólios.
* Uma instância de usuário poderá ser vinculado como dono à um projeto, processo ou portfólio.
* Uma instância de usuário poderá ser vinculado como responsavel à uma atividade.

###**Operação:** criarAtividade(nome,descricao,projeto,dataInicio,dataFim,responsaveis)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado. 
* Selecionar uma instância de processo.

**Pós-condições:** 
* Uma instância de atividade foi criada.
* Uma instância de atividade foi vinculado ao processo.
* Uma instância de cronograma poderá ser gerada a partir das datas das atividades.
* Uma instância de usuário poderá ser vinculada à uma instância de atividade.

###**Operação:** editarAtividade(nome,descricao,projeto,dataInicio,dataFim,responsaveis)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:** 
* Haver uma instância de atividade previamente criada.
* Ser dono do processo cuja atividade pertence.


**Pós-condições:** 
* A instância de atividade foi alterada.
* As datas da atividade foram alteradas no cronograma.
 


###**Operação:** excluirAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado.
* Haver uma instância de atividade previamente criada.
* Ser dono do processo cuja atividade pertence.

**Pós-condições:** 
* A instância de atividade foi excluída.
* Os usuários responsáveis por aquela instância de atividade não podem visualizar o processo se não estiverem designados à outras instâncias de atividade.
* A de atividade excluída nao fará mais parte da instância de cronograma de atividades 

###**Operação:** designarResponsavelDeAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:** 
* Estar logado.
* Ser dono do processo cuja atividade pertence.
* Haver uma instância de atividade previamente criada.

**Pós-condições:** 
* Uma instância de usuário foi designada como responsável para a atividade.
* O usuário responsável pela atividade terá as datas da atividade incluídas em seu cronograma.
* O usuário responsável pela atividade poderá finalizar a atividade.

###**Operação:** finalizarAtividade(atividade)

**Referências cruzadas:** Caso de Uso: Criar Atividade

**Pré-condições:**
* Estar logado.
* Existir uma instância de atividade previamente criada.
* Ser responsável pela atividade em questão.

**Pós-condições:** 
* Uma instância de atividade foi finalizada.
* As datas da atividade em questão foram retiradas do cronograma.

###**Operação:** criarProcesso(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Processo

**Pré-condições:** Estar logado

**Pós-condições:** 
* Uma instância de processo foi criada.
* Uma instância de processo foi vinculada ao usuário.

###**Operação:** editarProcesso(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Processo

**Pré-condições:** 
* Estar logado.
* Existir um processo previamente criado.
* Ser dono do processo em questão.

**Pós-condições:** 
* Uma instância de processo foi alterada.
* As datas do processo foram alteradas no cronograma.

###**Operação:** excluirProcesso(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Processo

**Pré-condições:** 
* Estar logado.
* Existir uma instância de processo previamente criada.
* Ser dono do processo em questão.

**Pós-condições:** 
* Uma instância de processo foi excluída.
* As atividades do processo em questão foram excluídas.
* As datas das atividades da instância de processo excluída não farão mais parte do cronograma.
* Os responsáveis das atividades pertencentes ao processo excluído não poderão visualizar o processo em questão.

###**Operação:** designarDonoDeProcesso(processo)

**Referências cruzadas:** Caso de Uso: Manter Processo

**Pré-condições:** 
* Estar logado.
* Haver uma instância de processo previamente criada.
* Ser dono da instância de processo.

**Pós-condições:** 
* Um usuário foi designado como dono de uma instância de processo.
* As datas do processo em quetão farão parte do cronograma do novo dono.
* O novo dono poderá visualizar as atividades pertencentes ao processo.
* O novo dono poderá criar novas atividades.
* O novo dono poderá excluir atividades pertencentes ao processo.
* O novo dono poderá editar atividades pertencentes ao processo.
* O novo dono poderá designar responsáveis para as atividades pertencentes ao processo.
* O novo dono poderá visualizar o projeto ao qual o processo pertence. 

###**Operação:** criarProjeto(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Projeto

**Pré-condições:** Estar logado

**Pós-condições:** 
* Uma instância de projeto foi criada.
* Uma instância de projeto foi vinculada ao usuário.

###**Operação:** editarProjeto(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Projeto

**Pré-condições:**
* Estar logado.
* Existir um projeto previamente criado.
* Ser dono do projeto em questão.

**Pós-condições:** 
* Uma instância de projeto foi editada.
* As datas da instância de projeto foram alteradas no cronograma.

###**Operação:** excluirProjeto(projeto)

**Referências cruzadas:** Caso de Uso: Manter Projeto

**Pré-condições:**
* Estar logado.
* Haver uma instância de projeto previamente criada.
* Ser dono da instância de projeto.

**Pós-condições:** 
* Uma instância de projeto foi excluída.
* As datas do projeto foram excluídas do cronograma.
* Os processos do projeto em questão foram excluídos.
* As atividades pertencentes aos processos do projeto em questão foram excluídas.

###**Operação:** designarDonoDeProjeto(projeto)

**Referências cruzadas:** Caso de Uso: Manter Projeto

**Pré-condições:**
* Estar logado.
* Haver uma instância de projeto previamente criada.
* Ser dono da instância de projeto.

**Pós-condições:** 
* Um usuário foi designado como dono de uma instância de projeto.
* As datas do projeto em questão farão parte do cronograma do novo dono.
* O novo dono poderá criar novos processos e atividades dentro da instância de projeto.
* O novo dono poderá visualizar os processos e atividades pertencentes ao projeto.
* O novo dono poderá editar processos e atividades dentro da instância de projeto.
* O novo dono poderá excluir processos e atividades dentro da instância de projeto.
* O novo dono poderá designar novos donos para a instância de projeto. 
* O novo dono poderá designar novos donos para os processos pertencentes à instância de projeto.
* O novo dono poderá designar novos usuários responsáveis pelas atividades dentro da instância de projeto.

###**Operação:** criarPortfólio(nome,descricao,dataInicio,dataFim,projetos)

**Referências cruzadas:** Caso de Uso: Manter Portfólio

**Pré-condições:** Estar logado.

**Pós-condições:**
* Uma instâcia de portfólio foi criada.
* Uma instância de portfólio poderá ter instâncias de projeto adicionadas posteriormente.
* Uma instância de portfólio poderá ter outros usuários vinculados como donos.
* O dono vinculado a instância de portfólio criada poderá visualizar até as atividades dos projetos e/ou processos vinculados ao portfólio.

###**Operação:** editarPortfólio(nome,descricao,dataInicio,dataFim,projetos)

**Referências cruzadas:** Caso de Uso: Manter Portfólio

**Pré-condições:** 
* Estar logado.
* Existir um portfólio previamente criado.
* Ser dono do portfólio em questão.

**Pós-condições:**
* Uma instância de portfólio foi editada.
* As datas da instância de portfólio foram alteradas no cronograma.

###**Operação:** excluirPortfólio(portfólio)

**Referências cruzadas:** Caso de Uso: Manter Portfólio

**Pré-condições:** 
* Estar logado.
* Existir um portfólio previamente criado.
* Ser dono do portfólio em questão.

**Pós-condições:**
* Uma instância de portfólio foi excluída.
* As datas do portfólio foram excluídas do cronograma.
* Os projetos, processos e atividades do portfólio em questão foram excluídos.

###**Operação:** designarDonoDePortfólio(portfólio)

**Referências cruzadas:** Caso de Uso: Manter Portfólio

**Pré-condições:** 
* Estar logado.
* Existir um portfólio previamente criado.
* Ser dono do portfólio em questão.

**Pós-condições:**
* Um usuário foi designado como dono de uma instância de portfólio.
* As datas do portfólio em questão farão parte do cronograma do novo dono.
* O novo dono poderá criar ou adicionar novos projetos,processos e atividades dentro da instância de portfólio.
* O novo dono poderá visualizar os projetos, processos e atividades pertencentes ao portfólio.
* O novo dono poderá editar projetos, processos e atividades dentro da instância de portfólio.
* O novo dono poderá excluir projetos, processos e atividades dentro da instância de prportfólioojeto.
* O novo dono poderá designar novos donos para a instância de portfólio. 
* O novo dono poderá designar novos donos para os projetos e processos pertencentes à instância de portfólio.
* O novo dono poderá designar novos usuários responsáveis pelas atividades dentro da instância de portfólio.

###**Operação:** gerarCronogramaDeProcesso(processo)

**Referências cruzadas:** Caso de Uso: Gerar Cronograma de Processo

**Pré-condições:** 
* Estar logado.
* Haver uma instância de processo previamente criada.
* Ser dono de uma instância de processo.
* Haver datas de início e fim estipuladas no processo.

**Pós-condições:**
* Uma instância de cronograma de processo foi criada.
* Somente os donos do processo terão acesso ao cronograma de processo.
* O cronograma de processo será automaticamente atualizado a cada edição do processo.

###**Operação:** gerarCronogramaPessoal(portfólio, projeto, processo, atividades)

**Referências cruzadas:** Caso de Uso: Gerar Cronograma Pessoal

**Pré-condições:** 
* Estar logado.
* Existir um portfólio, projeto, processo ou atividade previamente criados.
* Ser dono do portfólio em questão, caso queira as datas no cronograma.
* Ser dono do processo em questão, caso queira as datas no cronograma.
* Ser usuário responsável pela atividade em questão, caso queira as datas no cronograma.

**Pós-condições:**
* Uma instância de cronograma pessoal foi gerada.
* O dono de uma instância de portfólio possuirá em seu cronograma as datas do portfólio em questão, bem como dos projetos, processos e atividades à ele pertencentes.
* O dono de uma instância de projeto possuirá em seu cronograma as datas do projeto em questão, bem como dos processos e atividades à ele pertencentes.
* O dono de uma instância de processo possuirá em seu cronograma as datas do proceso em questão, bem como das atividades à ele pertencentes.
* o usuário responsável por uma instância de atividade possuirá em seu cronograma somente as datas da atividade em questão.

###**Operação:** gerarFeedback(atividade)

**Referências cruzadas:** Caso de Uso: Manter Feedback.

**Pré-condições:** 
* Estar logado.
* Estar vinculado à um processo.

**Pós-condições:**
* Uma instância de feedback foi criada.
* O usuário ques estiver vinculado à uma instância de processo poderá visualizar os feedbacks das atividades à ele pertencentes.