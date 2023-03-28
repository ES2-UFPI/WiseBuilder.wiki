# Atalhos
- [1ª Iteração](https://github.com/ES2-UFPI/WiseBuilder/wiki/Planejamento-de-Sprint#1%C2%BA-itera%C3%A7%C3%A3o)
- [2ª Iteração](https://github.com/ES2-UFPI/WiseBuilder/wiki/Planejamento-de-Sprint#2%C2%BA-itera%C3%A7%C3%A3o)
- [3ª Iteração](https://github.com/ES2-UFPI/WiseBuilder/wiki/Planejamento-de-Sprint#3%C2%BA-itera%C3%A7%C3%A3o)

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator
| --- | --- | --- | ---|
| 18/01/2022 | 0.1 | Sprint 1: Planejamento | [João Victor Melo](https://github.com/m3l4o) |
| 02/02/2022 | 0.2 | Sprint 1: Review       | [João Victor Melo](https://github.com/m3l4o) |
| 06/02/2022 | 0.3 | Sprint 1: Retrospective| [João Victor Melo](https://github.com/m3l4o) |
| 06/02/2022 | 0.4 | Sprint 2: Planejamento | [João Victor Melo](https://github.com/m3l4o) |
| 13/03/2022 | 0.5 | Sprint 3: Planejamento | [Wesley Vitor](https://github.com/alpha11000) |



# 1º Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 24/01/2022|
| Data de Término| 02/02/2022|
| Total de Pontos | 27 |
| Duração | 10 dias |
| Líder | [João Victor Melo](https://github.com/m3l4o) |

## Papéis
| Papel | Nome |
|:---|:---|
| Desenvolvedor e Avaliador |[João Victor Melo](https://github.com/m3l4o)|
| Desenvolvedor e Avaliador |[Lucas Bandeira](https://github.com/Lucasbanmir)|
| Desenvolvedor e Avaliador |[Vitor Melo](https://github.com/vitin-m)|
| Desenvolvedor e Avaliador |[Wesley Vitor](https://github.com/alpha11000)|
| Desenvolvedor e Avaliador |[Tabita Ribeiro](https://github.com/tabitaribeiro)|
## História Planejada do Sprint
| Backlog Item| Funcionalidade | Atividade | Descrição da Atividade | Issues | Pontos | Finalizada |
|---| :----------------| :-----------| :-----------------------|:-------------|-----| ----- |
|0|Estruturação do projeto|Estruturar pastas de projeto|Criação de pastas relacionadas à arquitetura utilizada.|[#1](https://github.com/ES2-UFPI/WiseBuilder/issues/1)|0|<ul><li>[x] </li></ul>|
|   1  | Gerenciamento de Componentes | Criar Entidade Componente| Criar entidade Componente, com atributos e métodos necessários para representar um componente, incluindo seus dados técnicos. | [#2](https://github.com/ES2-UFPI/WiseBuilder/issues/2)| 1 | <ul><li>[x] </li></ul> |
| 1  | Gerenciamento de Componentes | Criar repositório de Componente | Criar repositório de Componente, responsável por encapsular operações de banco de dados relacionadas a componentes, incluindo suas inserção, remoção e atualização. |  [#3](https://github.com/ES2-UFPI/WiseBuilder/issues/3)| 2 | <ul><li>[x] </li></ul>|
|1| Gerenciamento de Componentes | Implementar persistência de Componentes | Implementação das interfaces de acesso ao banco de dados definidas no repositório de Componente. | [#4](https://github.com/ES2-UFPI/WiseBuilder/issues/4) | 2 | <ul><li>[x] </li></ul>|
|1 | Gerenciamento de Componentes | Criar teste unitário | Criar teste unitário para validar as funcionalidades de gerenciamento de componentes.| [#5](https://github.com/ES2-UFPI/WiseBuilder/issues/5)| 4 | <ul><li>[x] </li></ul> |
|   1  | Gerenciamento de Componentes | Criar endpoints da API REST para gerenciamento de componentes| Criar endpoints da API REST para gerenciamento de componentes, permitindo a interação entre a página web e o banco de dados. | [#9](https://github.com/ES2-UFPI/WiseBuilder/issues/9)| 3 |  <ul><li>[x] </li></ul> |
|1 | Gerenciamento de Componentes  | Criar interface de gerenciamento de componentes | Criar interface de gerenciamento de componentes, permitindo inserir remover e atualizar componentes. | [#6](https://github.com/ES2-UFPI/WiseBuilder/issues/6)| 4 | <ul><li>[ ] </li></ul> |
|1 | Gerenciamento de Componentes  | Estruturar Banco de Dados | Criar as tabelas no banco de dados, e dos relacionamentos entre as mesmas. | [#10](https://github.com/ES2-UFPI/WiseBuilder/issues/6)| 4 | <ul><li>[x] </li></ul> |
| 2 | Atualização de Dados Voláteis dos Componentes | Criar entidade Scraper | Criar entidade Scraper, com atributos e métodos necessários para representar um Scraper. | [#7](https://github.com/ES2-UFPI/WiseBuilder/issues/7)| 1 | <ul><li>[x] </li></ul> |
| 2 | Atualização de Dados Voláteis dos Componentes | Criar serviço de orquestração de scraping| Criar serviço de orquestração de scraping, responsável por gerenciar requisições, respostas e contornar medidas antirobô | [#8](https://github.com/ES2-UFPI/WiseBuilder/issues/8)| 6 | <ul><li>[ ] </li></ul>|



## Avaliação do Desempenho
| Membro | Desempenho | Avaliação
|:---|:---|:---|
| [João Victor Melo](https://github.com/m3l4o) | Executou todos as atividades| 1.0 |
|  [Lucas Bandeira](https://github.com/Lucasbanmir)| Executou parcialmente as atividades | 0.8 |
| [Vítor Melo](https://github.com/vitin-m) | Executou todas as atividades | 1.1 |
| [Wesley Vitor](https://github.com/alpha11000) | Executou todas as atividades | 1.1 |
| [Tabita Ribeiro](https://github.com/tabitaribeiro) | ... | ... |

## Sprint Review

### Atividades

- [x] Estruturar Pastas de Projeto.
- [x] Criação das Classes dos Componentes.
- [x] Criação do Repositório dos Componentes.
- [x] Implementação da Persistência dos Componentes.
- [ ] Criação de Testes Unitários.
- [x] Criação de Endpoints para a API REST.
- [ ] Criação da Interface de Gerenciamento de Componentes.
- [x] Estruturação do Banco de Dados.
- [X] Criação da Entidade Scraper.
- [ ] Criação do Serviço de Orquestração de Scraping.

## Sprint Retrospective
### Problemas

- Divisão equivocada das atividades, grandes e interdependentes.
- A fraca padronização de escrita de código.
- O trabalho para implementação da arquitetura foi mal estimado.
- Pouca comunicação entre os membros do grupo.

### Ações
- Adoção de ferramentas de verificação de qualidade de código automáticas.
- Melhor coordenação no uso das ferramentas de comunicação.
- Maior esforço na subdivisão de funcionalidades, considerando sua relevância para os fluxos de uso da aplicação, bem como sua distribuição entre os membros.
***

# 2º Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 16/02/2022|
| Data de Término| 02/03/2022|
| Total de Pontos | 36 |
| Duração | 14 dias |
| Líder | [Vítor Melo Lopes](https://github.com/vitin-m) |

## Papéis
| Papel | Nome |
|:---|:---|
| Desenvolvedor e Avaliador |[João Victor Melo](https://github.com/m3l4o)|
| Desenvolvedor e Avaliador |[Lucas Bandeira](https://github.com/Lucasbanmir)|
| Desenvolvedor e Avaliador |[Vitor Melo](https://github.com/vitin-m)|
| Desenvolvedor e Avaliador |[Wesley Vitor](https://github.com/alpha11000)|
| Desenvolvedor e Avaliador |[Tabita Ribeiro](https://github.com/tabitaribeiro)|

## História Planejada do Sprint
| Backlog Item| Funcionalidade | Atividade | Descrição da Atividade | Issues | Pontos | Finalizada |
|---| :----------------| :-----------| :-----------------------|:-------------|-----| ----- |
|1| Gerenciamento de Componentes| Definição de *layout*. | Definição de *layout* para a tela de gerenciamento de componentes. | [#23](https://github.com/ES2UFPI/WiseBuilder/issues/23)| 3 |<ul><li> [x] </li></ul>  
|1| Gerenciamento de Componentes| Integração com a API. | Integração da API de gerenciamento de componentes com com o *Front-End* da aplicação. | [#22](https://github.com/ES2UFPI/WiseBuilder/issues/22)| 2 |<ul><li> [ ] </li></ul>  
|1| Gerenciamento de Componentes| Coleta das especificações dos componentes. | Coleta por meio de scraping e adição direta de especificações de peças. | [#28](https://github.com/ES2UFPI/WiseBuilder/issues/28)| 3 |<ul><li> [x] </li></ul>  
|2| Atualização de Dados Voláteis dos Componentes| Criação do Serviço de Orquestração de Scraping.|Criar serviço de orquestração de scraping, responsável por gerenciar requisições, respostas e contornar medidas antirobô.| [#8](https://github.com/ES2UFPI/WiseBuilder/issues/8)| 5 |<ul><li> [x] </li></ul>  
|2| Atualização de Dados Voláteis dos Componentes| Criação de Scrapers.| Criar *scripts* de raspagem de dados. | [#29](https://github.com/ES2UFPI/WiseBuilder/issues/29)| 4 |<ul><li> [x] </li></ul>  
|3| Busca de Componente | Criar serviço de interpretação de *string* de busca. | Criar serviço de tokenização e interpretação da *string* de busca. | [#30](https://github.com/ES2UFPI/WiseBuilder/issues/30)| 6 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Configuração da API para o serviço de busca. | Criação de *endpoints* para a funcionalidade de busca de componentes. | [#31](https://github.com/ES2UFPI/WiseBuilder/issues/31)| 2 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Criação da interface de busca. | Criar tela de listagem dos resultados da busca. | [#32](https://github.com/ES2UFPI/WiseBuilder/issues/32)| 6 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Criação da interface de componente. | Criar tela de componente. | [#33](https://github.com/ES2UFPI/WiseBuilder/issues/33)| 4 |<ul><li> [ ] </li></ul>  
|8| Emissão de Notificação | Emissão de notificações aos usuários. | Emissão de notifição  aos usuários por meio de um serviço de e-mail.| [#34](https://github.com/ES2UFPI/WiseBuilder/issues/34)| 1 |<ul><li> [ ] </li></ul>

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação
|:---|:---|:---|
| [João Victor Melo](https://github.com/m3l4o) | Executou todas as atividades. | 1.1 |
|  [Lucas Bandeira](https://github.com/Lucasbanmir)| Executou parcialmente as atividades. | 1 |
| [Vítor Melo](https://github.com/vitin-m) | Executou parcialmente as atividades. | 0.9 |
| [Wesley Vitor](https://github.com/alpha11000) | Executou parcialmente as atividades. | 1 |
| [Tabita Ribeiro](https://github.com/tabitaribeiro) | ... | 1 |
## Sprint Review
### Atividades Implementadas
- [x] Definição de layout.
- [ ] Integração da API com o front-end.
- [x] Coleta de especificações dos componentes.
- [x] Criação de serviço de orquestração de scraping.
- [x] Criação de scrapers.
- [ ] Criação do serviço de interpretação de string de busca.
- [ ] Configuração da API para o serviço de busca.
- [ ] Criação de interface de busca.
- [ ] Criação de interface de componente.
- [ ] Emissão de notificações aos usuários.

### Testes Implementados
| Nome | Issue |
| :--- | :---  |
|[João Victor Melo](https://github.com/M3l4o)|Criação de Scrapers. [#29](https://github.com/ES2-UFPI/WiseBuilder/issues/29)|
|[Vitor Melo](https://github.com/vitin-m)|Criar testes unitários. [#5](https://github.com/ES2-UFPI/WiseBuilder/issues/5)|
|[Wesley Vitor](https://github.com/alpha11000) | Serviço de orquestração de scrapers. [#8](https://github.com/ES2-UFPI/WiseBuilder/issues/8)
## Sprint Retrospective
### Problemas

- Atividades de maior carga não completadas. Possivelmente sobrecarregadas.
- Desenvolvimento/integração front-end lenta.

### Ações
- Alocação de mais membros do time no front-end para a última sprint.
- Maior foco na derivação de tarefas menores e mais focadas.

# 3º Iteração

## Informações do Sprint
| Descrição | Valor |
|:--- |:--- |
| Data de Início | 16/03/2023|
| Data de Término| 28/03/2023|
| Total de Pontos | 60 |
| Duração | 12 dias |
| Líder | [Wesley Vitor](https://github.com/alpha11000) |

## Papéis
| Papel | Nome |
|:---|:---|
| Desenvolvedor e Avaliador |[João Victor Melo](https://github.com/m3l4o)|
| Desenvolvedor e Avaliador |[Lucas Bandeira](https://github.com/Lucasbanmir)|
| Desenvolvedor e Avaliador |[Vitor Melo](https://github.com/vitin-m)|
| Desenvolvedor e Avaliador |[Wesley Vitor](https://github.com/alpha11000)|
| Desenvolvedor e Avaliador |[Tabita Ribeiro](https://github.com/tabitaribeiro)|

## História Planejada do Sprint
| Backlog Item| Funcionalidade | Atividade | Descrição da Atividade | Issues | Pontos | Finalizada |
|---| :----------------| :-----------| :-----------------------|:-------------|-----| ----- |
|1| Gerenciamento de Componentes| Integração com a API. | Integração da API de gerenciamento de componentes com o *Front-End* da aplicação. | [#22](https://github.com/ES2-UFPI/WiseBuilder/issues/22)| 2 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Criar serviço de interpretação de *string* de busca. | Criar serviço de tokenização e interpretação da *string* de busca. | [#30](https://github.com/ES2-UFPI/WiseBuilder/issues/30)| 6 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Configuração da API para o serviço de busca. | Criação de *endpoints* para a funcionalidade de busca de componentes. | [#31](https://github.com/ES2UFPI/WiseBuilder/issues/31)| 2 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Criação da interface de busca. | Criar tela de listagem dos resultados da busca. | [#32](https://github.com/ES2-UFPI/WiseBuilder/issues/32)| 6 |<ul><li> [ ] </li></ul>  
|3| Busca de Componente | Criação da interface de componente. | Criar tela de componente. | [#33](https://github.com/ES2-UFPI/WiseBuilder/issues/33)| 4 |<ul><li> [ ] </li></ul>  
|4| Seleção de Componentes | Verificação de Compatibilidade | Verficar as compatibilidades entre os componentes selecionados | [#51](https://github.com/ES2-UFPI/WiseBuilder/issues/51)| 4 |<ul><li> [ ] </li></ul>  
|5| Seleção de Componentes | Criação da interface de seleção de componentes. | Criar tela para seleção de componentes.| [#53](https://github.com/ES2-UFPI/WiseBuilder/issues/53)| 7 |<ul><li> [ ] </li></ul>  
|5| Sugestão de Componentes | Criação do serviço de sugestão de componentes. | Criar o serviço que indique os melhores componentes de acordo com uma finalidade e orçamento. | [#52](https://github.com/ES2-UFPI/WiseBuilder/issues/52)| 8 |<ul><li> [ ] </li></ul>  
|5| Sugestão de Componentes | Configuração da API para serviço de sugestão de componentes. | Criar enpoints para as funcionalidades de sugestão de componentes. | [#59](https://github.com/ES2-UFPI/WiseBuilder/issues/59)| 4 |<ul><li> [ ] </li></ul>  
|6| Gerenciamento de Usuários | Criação do serviço de cadastro e acesso à usuários. | Criar serviço para realizar operações de cadastro e acesso à usuários. | [#54](https://github.com/ES2-UFPI/WiseBuilder/issues/54)| 3 |<ul><li> [ ] </li></ul>  
|6| Gerenciamento de Usuários | Configuração da API para operações com usuários. | Criar endpoints para operações com usuários | [#55](https://github.com/ES2-UFPI/WiseBuilder/issues/55)| 4 |<ul><li> [ ] </li></ul>  
|6| Gerenciamento de Usuários | Criação de interface de cadastro e login de usuários. | Criar telas para realização de cadastro e login de usuários. | [#56](https://github.com/ES2-UFPI/WiseBuilder/issues/56)| 1 |<ul><li> [ ] </li></ul>  
|7| Gerenciamento de favoritos | Criação do serviço de gerenciamento de favoritos. | Criar do serviço que permita adicionar, remover e acessar favoritos. | [#57](https://github.com/ES-2UFPI/WiseBuilder/issues/57)| 3 |<ul><li> [ ] </li></ul>  
|7| Gerenciamento de favoritos | Configuração da API para o gerenciamento de favoritos. | Criar endpoints para a funcionalidade de gerenciamento de favoritos. | [#60](https://github.com/ES2-UFPI/WiseBuilder/issues/58)| 3 |<ul><li> [ ] </li></ul>  
|7| Gerenciamento de favoritos | Criação de interface de gerenciamento de favoritos. | Criar tela que permita ao usuário listar, acessar e deletar seus componentes favoritados. | [#58](https://github.com/ES2-UFPI/WiseBuilder/issues/60)| 3 |<ul><li> [ ] </li></ul>  

## Avaliação do Desempenho
| Membro | Desempenho | Avaliação
|:---|:---|:---|
| [João Victor Melo](https://github.com/m3l4o) | Executou todas as atividades. | 1 |
|  [Lucas Bandeira](https://github.com/Lucasbanmir)| Executou todas as atividades. | 1 |
| [Vítor Melo](https://github.com/vitin-m) | Executou todas as atividades. | 1 |
| [Wesley Vitor](https://github.com/alpha11000) | Executou todas as atividades. | 1 |
| [Tabita Ribeiro](https://github.com/tabitaribeiro) | ... | - |

## Sprint Review
### Atividades Implementadas
- [x] Integração do front-end Gerenciamento de Componentes com a API.
- [x] Criação serviço de interpretação de string de busca.
- [x] Configuração da API para o serviço de busca.
- [x] Criação da interface de busca.
- [ ] Criação da interface de componente.
- [ ] Verificação de Compatibilidade.
- [x] Criação da interface de seleção de componentes.
- [ ] Criação do serviço de sugestão de componentes.
- [ ] Criação de interface de componente.
- [x] Configuração da API para serviço de sugestão de componentes.
- [x] Criação do serviço de cadastro e acesso à usuários.
- [ ] Configuração da API para operações com usuários.
- [x] Criação de interface de cadastro e login de usuários.
- [ ] Criação do serviço de gerenciamento de favoritos.
- [ ] Configuração da API para o gerenciamento de favoritos.
- [x] Criação de interface de gerenciamento de favoritos.

## Sprint Retrospective
### Problemas

- Dificuldades de contornar problemas encontrados.


### Padrões de Projeto Adotados
- Factory, na instanciação de novos scrapers.
- Unidade de Trabalho, em tratamentos de comandos e eventos.
- Repositorio, na abstração de persistência e coleções.


