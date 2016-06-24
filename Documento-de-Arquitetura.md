#Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 23/03/2016 | 1.0    | Criação     | Anna   |
| 23/04/2016 | 1.1    | Refinamento | Akiyoshi|
| 23/06/2016 | 1.2    | Refinamento Final | Anna|


#Descrição
O documento de arquitetura aborda o comportamento da arquitetura e como as decisões e regras de negócio impactam na arquitetura do sistema. Esse documento tem como finalidade trazer uma visão geral da arquitetura usada no sistema.

#1. Introdução
## Finalidade
Este documento tem o objetivo de descrever a arquitetura do sistema SisGP (Sistema Gerenciador de Projetos). Nele estão presentes informações estruturais da aplicação, necessárias ao bom entendimento da disposição organizacional do mesmo. Projetistas e desenvolvedores devem fazer uso deste documento para obter detalhes sobre a visão lógica do sistema, ou seja, seu esquema de pacotes, subsistema, organização em camadas e demais componentes.

##Escopo
Este artefato refere-se ao sistema SisGP.

#2. Memórias Técnicas
##Memória Técnica – Demanda do Software em criar várias instâncias de objetos.

* Fator de Significância Arquitetural: uma preocupação do sistema está com o desempenho da aplicação em gerar várias instâncias, leva a crer que seria melhor algo que reduzisse esse código de criação.

* Solução: sugere-se o uso de um padrão de projeto chamado Factory Method. Sendo esse padrão da categoria criacional, o qual encapsula a escolha da classe concreta a fazer a criação de tais instâncias.

Pendências: não se aplica

* Alternativas: outras soluções apoiadas em padrões de projeto GRASP e GoF poderiam ser aplicadas, como o Prototype, porém haveria um trabalho maior para modificar as instâncias e as tornar o objeto desejado.


##Memória Técnica – Demanda do Software atualizar as organizações.

* Fator de Significância Arquitetural: uma preocupação do sistema está com o desempenho da aplicação em atualizar os dados das organizações é relevante, e cada objeto da aplicação precisa ser atualizado corretamente.

* Solução: sugere-se o uso de um padrão de projeto chamado Visitor. Sendo esse padrão da categoria comportamental, o qual permite atualizações específicas em tipos de objetos ou em coleções de objetos.

* Pendências: Há a necessidade de atualizar os dados em uma certa ordem.

* Alternativas: Não há alternativas que se encaixe no contexto.


##Memória Técnica – Demanda do Software atualizar as organizações na ordem correta.

* Fator de Significância Arquitetural: uma preocupação do sistema está com a atualização adequada das datas das organizações do software precisa ser aliviada.

* Solução: sugere-se o uso de um padrão de projeto chamado Template Method. Sendo esse padrão da categoria comportamental, que permite seguir um padrão estabelecido de sequencia de ações requeridas pelo programador.

* Pendências: Não se aplica.

* Alternativas: Não há alternativas que se encaixe no contexto.


##Memória Técnica – Demanda do Software em alterar a demonstração de usuário.

* Fator de Significância Arquitetural: uma preocupação do sistema está com a demonstração do tipo de usuário que expôs sua opinião em determinada organização. 

* Solução: sugere-se o uso de um padrão de projeto chamado Strategy. Sendo esse padrão da categoria comportamental, que permite alterar determinadas ações dependendo da estratégia requerida.

* Pendências: Não se aplica.

* Alternativas: Há como alternativa, mantendo as soluções desejáveis os padrões State e Adapter, porém ambos deixariam a desejar no quesito semântica.

#3.Representação Arquitetural
Para o desenvolvimento do SisGP foi considerado o padrão arquitetural MVC (Model - View - Controller) baseado na arquitetura do Framework Rails.. Possibilitando um maior reaproveitamento de código, garantindo facilidade de Manutenção, clareza na divisão de tarefas, e sobre o aspecto da manutenção tem um código mais limpo. Devido a interação entre os pacotes MVC ocorrer de forma que a View somente se comunicará com a Controller, a Controller somente se comunicará com o Domínio e com a Model, a arquitetura utilizada no projeto será estrita.
No SisGP o controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais. 

#4. Metas e Restrições de Arquitetura
Para a proposta da arquitetura, foram considerados fatores como finalidade do sistema e ambiente de execução. Sendo assim, a arquitetura a ser adotada precisaria atender às seguintes características:  
* Disponibilidade: O sistema deve estar disponível 24 horas por dia, 7 dias por semana.
* Manutenibilidade: Por necessitar estar no ar 24 horas por dia, o que exige uma flexibilidade a permitir a manutenção fácil e rápida do mesmo.
* Extensibilidade: Possivelmente serão necessárias atualizações e extensões do software. Portanto, sua arquitetura deve ser projetada com o objetivo de facilitar esta tarefa. 
* Reusabilidade: Para que seja possível a utilização de classes e componentes em outros projetos, favorecendo o tempo de produção e a qualidade do produto gerado. 
* Segurança: o sistema deve impedir que usuários não autorizados tenham acesso a dados e funcionalidades restritas.
* Suportabilidade: O sistema deverá funcionar em navegadores web com html5.
* Implementação: O sistema deverá ser implementado em sua versão web com Rails, Banco de dados relacional MySQL.
O sistema deverá ser implementado de forma à possibilitar a consulta de informação como um servidor Restfull.

#5.Visões Arquiteturais

##Visão de Casos de Uso
Os casos de uso deste sistema estão listados a seguir, e cada um deles está relacionado a um ator: 

![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Caso%20de%20Uso.png)

##Visão Lógica
###Visão Geral
Como já dito anteriormente, a aplicação utiliza o padrão MVC(Model-View-Controller). Então, é possível organizar a aplicação em pacotes. A imagem abaixo, trás a arquitetura do sistema, as setas representam a comunicação entre os pacotes. 

###Visão de Camadas
O SisGP apresenta três camadas de aplicação que são desenvolvidas com essa arquitetura, são elas:
* Camada de Action View: Camada onde encontramos todas representações visuais, onde o usuário atua diretamente.
* Camada de Domínio: contém todas as regras de negócio do sistema.
* Camada de Controller: Essa camada conterá as interações necessárias para integrar a camada de negocio com a camada de Apresentação.
* Camada de Active Record: Essa camada conterá todas as interações necessárias para integrar o banco de dados com os objetos de negocio.
A figura a seguir demonstra a visão geral da arquitetura do sistema.


####Pacote de Apresentação

####Pacote de Integração

####Pacote de Persistência

##Visão de Implantação