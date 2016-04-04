#Contratos de Operações
![](https://github.com/joao-henrique/SisGP/blob/master/ImagensProjeto/Contrato%20de%20Opera%C3%A7%C3%A3o%20.png)



##Descrição 


###**Operação:** criarProjeto(nome,descricao,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Projeto

**Pré-condições:** Está logado

**Pós-condições:** Uma instância de projeto foi criada e vinculada ao usuário.





###**Operação:** criarAtividade(nome,descricao,projeto,dataInicio,dataFIm)

**Referências cruzadas:** Caso de Uso: Manter Atividade

**Pré-condições:** Está logado, e selecionar uma instancia de projeto.

**Pós-condições:** Uma instância de atividade foi vinculado ao projeto.





###**Operação:** criarPortfólio(nome,descricao,projetos)

**Referências cruzadas:** Caso de Uso: Manter Portfólio

**Pré-condições:** Ter projetos vinculados ao seu perfil

**Pós-condições:** Uma instâcia de portfólio terá vinculado um ou mais projetos





###**Operação:** cadastrarUsuário(nome,email,senha)

**Referências cruzadas:** Caso de Uso: Manter Usuário

**Pré-condições:** 

**Pós-condições:** Uma instância de Usuário foi criado.


###**Operação:** logar(nome,email,senha)

**Referências cruzadas:** Caso de Uso: Manter Login

**Pré-condições:** 

**Pós-condições:** Uma sessão é criada, essa sessão permite criar projetos,portfólios, e atividades