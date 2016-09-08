#Sistema Gerenciador de Processos

É um sistema que permite o controle de atividades, vinculadas a um processo, no qual este processo pode ou não estar vinculado a um projeto, e este pode ou não estar vinculado a um portifólio.

Ao acessar o sistema, o usuário poderá visualizar suas atividades as quais foi cadastrado como responsável, visualizar seu cronograma pessoal de atividades, criar um projeto, criar um processo, e atividades.

O dono de um portifólio poderá atribuir usuários como sendo donos deste, dando-os o poder de dono(criar e/ou vincular um projeto, criar e/ou vincular processo, e criar atividades para o processo criado).

O dono de um projeto poderá atribuir usuários como sendo donos deste, dando-os poder de dono(criar e/ou vincular um processo, criar atividades, vinculá-lo a um portfolio(caso ja nao haja um portfolio vinculado criado pelo mesmo).

O dono de um processo poderá atribuir usuários como sendo donos deste, dando-os o poder de dono(criar atividades e vincular este a um projeto(caso nao tenha nenhum projeto vinculado) criado pelo mesmo).



--

--

--Ao criar um Portfolio, o sistema pedirá informações como nome, data de inicio, data de fim, e poderá vincular um ou mais projetos caso exista algum criado pelo mesmo. O sistema também permitirá a criação de portfolios sem projetos, sendo possível a adição destes posteriormente.

Ao criar um projeto, o sistema pedirá informações como nome, data de inicio, data de fim, e poderá vincular um ou mais processos caso exista algum criado pelo mesmo. O sistema também permitirá a criação de um projeto sem processos, sendo possível a adição destes posteriormente.

Ao criar uma atividade, o sistema pedirá informações como nome, data de inicio, data de fim e responsáveis pela atividade, e o processo a qual esta atividade será vinculada. O sistema NÃO permitirá a criação de uma atividade sem vinculá-la a um processo.

Ao criar (Portfolio, projeto e/ou processo) o criador vira dono deste, e apenas o dono poderá criar atividades para o processo, o qual poderá ser vinculado a um projeto, o qual poderá ser vinculado a um portfolio.

Um Portfolio conterá nenhum ou vários Projetos, mas um projeto pertencerá a nenhum ou apenas um portifólio.

Um projeto conterá nenhum ou vários processos, mas um processo pertencerá a nenhum ou apenas um projeto.

Um processo conterá nenhuma ou várias atividades, e as atividades são individuais, ou seja, pode ser repetida, mas OBRIGATORIAMENTE pertencerá a apenas um processo.

Apenas os responsáveis e donos poderão editar as atividades.

Apenas os donos do processo poderão criar atividades.

Apenas os donos poderão excluir seus projetos, processos e/ou portfolios.

Todos os processos gerarão um cronograma do processo, que apenas será visualizado por aqueles que estão relacionado à este processo.

Todos os usuarios poderão gerar seu cronograma pessoal, contendo todas as atividades as quais foi designado como responsável.

Os usuarios responsaveis poderão visualizar apenas até o nível de processo.

Os donos de portfolio, poderão visualizar até as atividades.

Os donos de projetos poderão visualizar até as atividades, não podendo ver o restante do portfolio(outros projetos).

Apenas poderá visualizar o que lhe foi designado até o baixo nível da hierarquia:

Portfolio -> Projeto -> Processo -> Atividade

***
