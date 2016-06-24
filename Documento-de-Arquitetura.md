Histórico de Revisão

| Data       | Versão | Modificação | Autor  |
|------------|--------|-------------|--------|
| 23/03/2016 | 1.0    | Criação     | Anna   |
| 23/04/2016 | 1.1    | Refinamento | Akiyoshi|
| 23/06/2016 | 1.2    | Refinamento Final | Anna|


# Descrição
O documento de arquitetura aborda o comportamento da arquitetura e como as decisões e regras de negócio impactam na arquitetura do sistema. Esse documento tem como finalidade trazer uma visão geral da arquitetura usada no sistema.

#**1.Introdução
##1.1. Finalidade
Este documento tem o objetivo de descrever a arquitetura do sistema SisGP (Sistema Gerenciador de Projetos). Nele estão presentes informações estruturais da aplicação, necessárias ao bom entendimento da disposição organizacional do mesmo. Projetistas e desenvolvedores devem fazer uso deste documento para obter detalhes sobre a visão lógica do sistema, ou seja, seu esquema de pacotes, subsistema, organização em camadas e demais componentes.

#**2.Memórias Técnicas
##Memória Técnica 1:Demanda do Software em criar várias instâncias de objetos.

###Fator de Significância Arquitetural: 
Uma preocupação do sistema está com o desempenho da aplicação em gerar várias instâncias, leva a crer que seria melhor algo que reduzisse esse código de criação.

###Solução: 
Sugere-se o uso de um padrão de projeto chamado Factory Method. Sendo esse padrão da categoria criacional, o qual encapsula a escolha da classe concreta a fazer a criação de tais instâncias.

###Pendências: 
Não se aplica

###Alternativas:
Outras soluções apoiadas em padrões de projeto GRASP e GoF poderiam ser aplicadas, como o Prototype, porém haveria um trabalho maior para modificar as instâncias e as tornar o objeto desejado.

##Memória Técnica 2: Demanda do Software atualizar as organizações.

###Fator de Significância Arquitetural: 
Uma preocupação do sistema está com o desempenho da aplicação em atualizar os dados das organizações é relevante, e cada objeto da aplicação precisa ser atualizado corretamente.

###Solução: 
Sugere-se o uso de um padrão de projeto chamado Visitor. Sendo esse padrão da categoria comportamental, o qual permite atualizações específicas em tipos de objetos ou em coleções de objetos.

###Pendências: 
Há a necessidade de atualizar os dados em uma certa ordem.

###Alternativas: 
Não há alternativas que se encaixe no contexto.


##Memória Técnica 3: Demanda do Software atualizar as organizações na ordem correta.

###Fator de Significância Arquitetural: 
Uma preocupação do sistema está com a atualização adequada das datas das organizações do software precisa ser aliviada.

###Solução: 
Sugere-se o uso de um padrão de projeto chamado Template Method. Sendo esse padrão da categoria comportamental, que permite seguir um padrão estabelecido de sequencia de ações requeridas pelo programador.

###Pendências: 
Não se aplica.

###Alternativas: 
Não há alternativas que se encaixe no contexto.

##Memória Técnica 4: Demanda do Software em alterar a demonstração de usuário.

###Fator de Significância Arquitetural: 
Uma preocupação do sistema está com a demonstração do tipo de usuário que expôs sua opinião em determinada organização. 

###Solução: 
Sugere-se o uso de um padrão de projeto chamado Strategy. Sendo esse padrão da categoria comportamental, que permite alterar determinadas ações dependendo da estratégia requerida.

###Pendências: 
Não se aplica.

###Alternativas: 
Há como alternativa, mantendo as soluções desejáveis os padrões State e Adapter, porém ambos deixariam a desejar no quesito semântica.

#**. Representação da Arquitetura**


Para o desenvolvimento do SisGP foi considerado o padrão arquitetural MVC (Model - View - Controller), que faz a separação da camada de dados, das regras de negócio. Possibilitando uma maior reaproveitamento de código, garantindo facilidade de Manutenção, clareza na divisão de tarefas, e sobre o aspecto da manutenção tem um código mais limpo
 
No SisGP o controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais

![](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/Modelo%20de%20comportamento%20de%20arquitetura.png)

###**2. Metas e Restrições de Arquitetura**

O SisGP tem por objetivo ser um sistema que possa permitir aos usuários criar projetos atividades assim como definir datas para tais ações. Por isso, o sistema deverá ser web garantindo que qualquer pessoa com acesso a internet possa utilizar o sistema. Além disso, a arquitetura do sistema deve ser implementada de modo a permitir que as informações possam ser consultadas seguindo um padrão de Restfull. 

###**3. Visão de Caso de Uso**

![](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/Caso%20de%20Uso%20.png)

###**4. Visão Lógica**

Nessa seção, está descrito os elementos de design que são importantes para a arquitetura do sistema. Está descrito a organização do projeto em pacotes lógicos.

Como já dito anteriormente, a aplicação utiliza o padrão MVC(Model-View-Controller). Então, é possível organizar a aplicação em pacotes. A imagem abaixo, trás a arquitetura do sistema, as setas representam a comunicação entre os pacotes.

####**Visão de Camadas:**

O SisGP apresenta três camadas de aplicação que são desenvolvidas com essa arquitetura, são elas:

**Camada de Apresentação:** Camada onde encontramos todas representações visuais, onde o usuário atua diretamente.

**Camada de Negócio:** contém todas as regras de negócio do sistema.

**Camada e Integração:** Essa camada conterá as interações necessárias para integrar a camada de negocio com a camada de Apresentação.

**Camada de Persistência:** Essa camada conterá todas as interações necessárias para integrar o banco de dados com os objetos de negocio.

####**Tecnologias adotadas**

**Camada de Apresentação:** Contém arquivos com extensão html.erb, para aplicação web,e a versão mobile contará com arquivos .html, Ionic, Bootstrap

**Camada de Negócios:** Nessa camada as regras de negocio, serão encontradas nas controllers que são implementadas no rails

**Camadas de Integração:** Restfull…..

**Camada de Persistência:** Essa camada usará a tecnologia de mapeamento model para  estrutura de dados, que o Rails oferece, juntamente com seu executor de tarefas Rake.


###5. Visão de Processos
####5.1 - Diagrama de atividade - Gerenciar Processo
![](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/DiagramaAtividade%20-%20Fazer%20Login.jpg)

###6. Visão de Implatação

O SisGP é uma aplicações web, portanto necessita estar posicionado em um servidor que possa responder as requisições de outras máquinas no acesso ao software. Portanto obedecerá a regra cliente/servidor, além disso o servidor participa estabelecendo a comunicação com uma base de dados. Essa comunicação é feita através da linguagem SQL, que já é um padrão de uso da equipe durante desenvolvimentos e o padrão escolhido na definição arquitetural.


###7. Visão de Implementação(Diagrama de Classe)

![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Diagrama%20de%20Classe.png)

