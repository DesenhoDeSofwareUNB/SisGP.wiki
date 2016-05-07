Além dos padrões que se encontram no MVC utilizado aplicado no Rails: <br><br>
Controladora - Que seria o "C" do MVC(Model, View, Controller).<br>
Alta Coesão - Onde na arquitetura MVC, cada classe exerce o seu papel específico.<br>
Baixo Acoplamento - Facilitando a troca de mecanismos de interface e acesso a dados. <br>
Invenção Pura - A classe ActiveRecord padrão do rails que faz o mapeamento para o banco. <br>
Indireção - Onde as classes de controle são um mediador entre as modelos e as views.<br><br>
O grupo identificou os seguintes padrões GRASP no domínio do projeto:<br><br>



### Criador
####No diagrama de classe
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/criador_no_diagrama_de_classe.png)
####No diagrama de sequencia
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/criador_diagrama_de_sequencia.png)
####No diagrama de colaboração
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/criador_diagrama_de_colaboracao.png)
####No código 
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/criador_no_codigo.png)

### Polimorfismo
####No diagrama de Classe
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/polimorfismo_no_diagrama_de_classe.png)
####No código
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/polimofirsmo_no_codigo_2.png)
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/polimofirsmo_no_codigo_1.png)

### Invenção Pura
A classe abstrata Organização atribui um conjunto de responsabilidades para as classes que herdam ela, possibilitando a alta coesão, baixo acoplamento e o reuso.
####No diagrama de classe
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/invencao_pura_no_diagrama_de_classe.png)
####No código
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/polimofirsmo_no_codigo_2.png)

### Variações Protegidas
Se caso houver uma variação nos em Portfólio, Projeto ou Processo, ou até mesmo a inclusão de uma nova classe do tipo organização, devido a uma necessidade do cliente, isso não terá impacto sobre outros elementos graças a classe Organização.
####No código
![](https://github.com/DesenhoDeSofwareUNB/SisGP/blob/master/ImagensProjeto/Padroes/polimofirsmo_no_codigo_2.png)<br><br>

** A modelagem não está 100% de acordo com a implementação por motivos de recursos na tecnologia, mas será atualizada na próxima iteração.