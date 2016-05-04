Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 21/04/2016 | 1.0    | Criação     | João   |
| 24/04/2016 | 1.1    | Refinamento | Anna   |

#Modelo de Domínio
![Modelo de Domínio](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/Modelo%20de%20Dominio%20v02.png)
##1 - Introdução
Esse documento tem por objetivo apresentar o modelo de domínio. A finalidade desse modelo é apresentar os produtos e eventos importantes para o domínio do negócio, detalhar uma entidade de negócio e comparar formalmente os resultados da modelagem de objeto com a visão dos envolvidos. [1]

##2 - Classes organizacionais
Nessa seção vamos apresentar or domínios, suas relações.

####2.1 - Usuário
Esse domínio diz respeito ao usuário do sistema, agente que executa algumas atividades iniciais do sistema.

####2.2 - Processo 
Este domínio diz respeito aos ao conjunto de atividades formadoras de um processo, tendo ele início e fim definidos, podendo ou não ser relacionado à um projeto.


####2.3 - Projeto
Esse domínio diz respeito à organização das atividades, com início e fim definidos, e sequência de atividades relacionadas, e uma equipe de gerência

####2.4 - Portfólio
Grupo de projetos pertecentes ao mesmo Administrador, que são pertencentes ao mesmo tipo definido pelo administrador

####2.5 - Atividades
Esse diz respeito ao grupo de ações que compoẽm um projeto,as atividades também possuem tempo definido e dentro de um projeto são sequências.

####2.6 - Comentários
Domínios referentes à feedbacks dados a uma determinada atividade.

####2.7 - Anexos
Domínios referentes ao upload de arquivos em uma determinada atividade.


##Referências
[1] **Detalhamento do Fluxo de Trabalho: Desenvolver um Modelo de Domínio**. Disponível em: <http://www.wthreex.com/rup/process/workflow/busmodel/wfs_dm.htm>. Acesso em 09 setembro 2015.