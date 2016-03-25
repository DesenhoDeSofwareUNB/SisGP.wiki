### Descrição
O documento de arquitetura aborda o comportamento da arquitetura e como as decisões e regras de negócio impactam na arquitetura do sistema. Esse documento tem como finalidade trazer uma visão geral da arquitetura usada no sistema.


**1. Representação da Arquitetura**


Para o desenvolvimento do SisGP foi considerado o padrão arquitetural MVC (Model - View - Controller), que faz a separação da camada de dados, das regras de negócio. Possibilitando uma maior reaproveitamento de código, garantindo facilidade de Manutenção, clareza na divisão de tarefas, e sobre o aspecto da manutenção tem um código mais limpo
 
No SisGP o controlador interpreta as entradas externas fornecidas pelo usuário e mapeia essas ações em comandos que são enviados para a camada Modelo ou para a camada de visualização. Uma vez que isso foi feito a modelo responde solicitações sobre seu estado e responde a instruções para mudar de estado. Por fim a camada de visualização apresenta informações aos usuários através de combinações visuais e textuais, na visão não é possível entender como é feita a geração

**1. Metas e Restrições de Arquitetura**

O SisGP tem por objetivo ser um sistema que possa permitir aos usuários criar projetos atividades assim como definir datas para tais ações. Por isso, o sistema deverá ser web garantindo que qualquer pessoa com acesso a internet possa utilizar o sistema. Além disso, a arquitetura do sistema deve ser implementada de modo a permitir que as informações possam ser consultadas seguindo um padrão de Restfull. 

3. Visão de Caso de Uso



1. Visão Lógica




1. Visão de Processos
1. Visão de Implatação
1. Visão de Implementação
1. Visão de Dados 

