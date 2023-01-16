## Básico de MariaDB
MariaDB é um Sistema de Gerenciamento de Banco de Dados alternativo ao mySQL, sendo mais performático e leve do que o mesmo.
### Instalação
Para realizar a instalação do MariaDB, primeiramente deve-se fazer o download do instalador do mesmo, o qual pode ser feito a partir do site oficial (https://mariadb.org/mariadb/all-releases/), onde deve-se escolher a versão de interesse, certificando-se de baixar a versão compatível com seu sistema operacional, neste tutorial, utilizou-se do sistema operacional Windows. Logo após, deve-se executar o arquivo baixado, onde se deve selecionar a opção **Next** na janela que é exibida, de forma que a próxima janela a ser mostrada será a seguinte:

![](https://i.imgur.com/4641UNq.png)

Onde se deve marcar a caixa de seleção "I accept the terms in  the License Agreement", clicando-se novamente no botão **Next** logo em seguida, para esta e para a próxima janela que será exibida. Após isso, será mostrada a seguinte tela:

![](https://i.imgur.com/CBmryG1.png)

Nesta deverá ser informada a senha desejada para o banco de dados, e o diretório em que os dados serão armazenado. Ao clicar em **Next**, selecione a porta TCP sobre a qual o banco de dados deverá funcionar, 
conforme é mostrado a seguir:

![](https://i.imgur.com/lf2NAfx.png)

Clica-se em **Next** novamente, e logo em seguida em install, dando-se as devidas permissões ao instalador. Ao final, basta selecionar a opção **Finalizar**, concluindo-se assim a instalação da ferramenta.

### Utilização
Tendo-se a ferramenta instalada, pode-se partir para a utilização da mesma. Note que, ao fim da instalação, será possível acessar um programa cujo nome é **HeidiSQL**, o qual você deverá abrir, de forma que a seguinte tela seja exibida:

![](https://i.imgur.com/GqR9mtb.png)

Esta se trata da tela de gerenciamento de sessão, onde, uma nova deve ser criada para o banco de dados, clicando-se no botão **Nova**, na parte inferior esquerda da tela, em que será mostrado a seguinte tela:

![](https://i.imgur.com/B5NBURM.png)

Onde poderá ser escolhido um nome para a sessão (alterando o campo Nome da sessão, o qual por padrão possui o valor "unnamed"), além de que se deve preencher o campo de **Senha** conforme a que foi escolhida durante a instalação. Ao atribuir todos os valores de interesse, deve-se clicar em **Abrir**.

![](https://i.imgur.com/1AiEIW0.png)

Na tela aberta, para poder de fato interagir como o banco de dados, pode-se clicar na aba "Arquivo -> Nova aba para consulta" ou simplesmente utilizar o atalho Ctrl + T, de forma que, na nova aba aberta, pode-se inserir os comandos a serem executados no banco de dados, onde, para isto, deve-se clicar no botão **Executar SQL**, na parte superior da janela, ou por meio do atalho **F9** do teclado.

### Exemplo de manipulação de tabelas

No MariaDB a linguagem utilizada na criação/manipulação das bases de dado é a SQL, a qual se trata de uma linguagem criada especialmente para se trabalhar com bancos de dados relacionais. A seguir, é mostrado um exemplo simples de como se pode fazer a utilização da mesma, onde será mostrado a criação de um sistema simples de gerenciamento de clientes.
Primeiramente, é importante fazer a criação da base de dados em si, onde serão criadas as tabelas desejadas. Isto pode ser feito da seguinte forma:
```sql 
    CREATE DATABASE gerencia
```
Onde, neste caso, a mesma será nomeada como **gerenciamento**. É importante notar que, neste caso não se utilizou ponto e virgula (;) ao final da linha, porém, em casos em que várias mais de uma linha de código precise ser executado em sequencia, o uso desta se faz necessário.
O próximo passo é selecionar essa base de dados como ambiente onde se deseja trabalhar, o que pode ser feito utilizando o comando **USE**, conforme mostrado abaixo:
```sql
    USE gerencia
```
Agora pode-se iniciar a criação das tabelas de fato, isto é, as estruturas de dados onde os as informações serão guardadas. Neste exemplo em específico, deseja-se criar a tabela **Clientes**, com os atributos: id, nome e telefone. Para isto utiliza-se do seguinte comando:
```sql 
    CREATE TABLE clientes(
        id INT,
        nome VARCHAR(50),
        telefone VARCHAR(11)
    )
```
Nesta tabela criada, definiu-se **id**como sendo do tipo inteiro, enquanto nome e telefone são representados por uma cadeia de caracteres, onde o valor dentro dos parênteses representam o tamanho máximo dessas cadeias.
Para inserir instancias dentro de uma tabela, deve-se utilizar do comando **INSERT**.  Neste caso, se deseja inserir na tabela um cliente cujo nome seja "José", id tenha o valor 1, e telefone (00)0000-0000. Isto é feito por meio do comando mostrado abaixo.
```sql 
    INSERT INTO clientes(id, nome, telefone) 
    VALUES (1, "José", "00000000000");
```
Para verificar se a operação ocorreu com sucesso, pode-se clicar sobre o nome da tabela no painel esquerdo da aplicação, e logo em seguida clicar na aba **dados**, a qual é exibida na parte superior da tela, assim como nas imagens:

![](https://i.imgur.com/iqJSNdg.png)

![](https://i.imgur.com/lhmNaXA.png)

Fez-se a inserção de outras instancias nesta tabela, de forma que a mesma passou a possuir os seguintes valores:

![](https://i.imgur.com/WX9PQ4h.png)

Tendo-se estes valores inseridos, é possível fazer a seleção de itens dessa tabela por meio do comando SELECT, no qual podem ser inseridos filtros para delimitar os elementos que se deseja. Para fazer a seleção de todos os itens de uma tabela, basta apenas que nenhuma restrição seja aplicada, como por exemplo:
```sql 
    SELECT * FROM clientes
```
Onde se obtém:

![](https://i.imgur.com/BeJFM49.png)

O símbolo (*) indica que todas as colunas dos elementos serão mostradas. Caso se queira filtrar colunas especificas dos elementos, basta substituir esse símbolo pelo nome das colunas que se deseja, separando-os por vírgula (,), da seguinte forma:
```sql 
    SELECT id, nome FROM clientes
```
Onde apenas as seguintes colunas são selecionadas:

![](https://i.imgur.com/7dMaAKL.png)

Já para se aplica filtros sobre quais os elementos devem satisfazer, deve-se utilizar da cláusula **WHERE** seguida das restrições que se deseja aplicar:
```sql 
    SELECT id, nome FROM clientes WHERE id > 2
```
A partir deste comando, serão mostrados apenas os elementos cujos id's forem maior do que 2, além de só os campos id e nome dos mesmos serem selecionados:

![](https://i.imgur.com/v00bE17.png)

É possível também fazer a remoção de elementos da tabela, utilizando-se do comando **DELETE**, seguido das restrições para a deleção por meio da utilização de **WHERE**, sendo de grande importância que estas delimitações sejam de fato colocadas, pois, caso contrário, todos os elementos da tabela serão deletados.
```sql
    DELETE FROM clientes WHERE id = 2
```
Nesse exemplo, o cliente cujo id é igual a 2 será removido, isto é, a cliente Maria.

 ![](https://i.imgur.com/UdAHO6x.png)

Se pode atualizar valores da tabela por meio do comando **UPDATE**. Caso se queira atualizar o nome do cliente com id=4, para Elane Silva, por exemplo, pode-se fazer isso utilizando do comando:
```sql
    UPDATE clientes SET nome = "Elane Silva" WHERE id = 4
```
Onde, ao selecionar os valores da tabela, pode-se verificar que a alteração de fato ocorreu:

![](https://i.imgur.com/OKZhFhE.png)

Existem ainda outros comandos os quais podem ser utilizados, como **DROP** , o qual é utilizado para descartar tabelas ou bases de dados; **ALTER TABLE**, que é usado para alterar propriedades da tabela; **GRANT e REVOKE**, os quais permitem gerenciar as permissões dos usuários da base de dados; dentre vários outros.