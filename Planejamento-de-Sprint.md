# Atalhos
- [1ª Iteração]()
- [2ª Iteração]()
- [3ª Iteração]()

# Histórico de revisões deste documento
| Data | Versão | Descrição | Ator
| --- | --- | --- | ---|
| 18/01/2022 | 0.1 | Sprint 1: Planejamento | [João Victor Melo](https://github.com/m3l4o) |
| 02/02/2022 | 0.2 | Sprint 1: Review       | [João Victor Melo](https://github.com/m3l4o) |
| 06/02/2022 | 0.3 | Sprint 1: Retrospective| [João Victor Melo](https://github.com/m3l4o) |
| 06/02/2022 | 0.4 | Sprint 2: Planejamento | [João Victor Melo](https://github.com/m3l4o) |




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
...

***

# 3º Iteração
...

