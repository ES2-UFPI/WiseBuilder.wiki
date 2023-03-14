# React
O React é uma é uma biblioteca front-end JavaScript utilizada na construção de aplicativos desktop, web e mobile.

Utilizaremos no nosso projeto o React com o TypeScript, que é uma biblioteca para tipar variáveis em Javascript.

**Usaremos como base, o S.O. Windows nesse tutorial.**

## Visão Geral
* React é uma biblioteca javascript para a construção de interface de usuário.
* TypeScript é uma biblioteca para tipar variáveis em Javascript.
* React é uma biblioteca declarativa e baseada em componentes.

## Instalação

Para utilizar o React, é necessário instalar o Node.js na máquina, seu instalador pode ser baixado a partir do site oficial [https://nodejs.org/en/](https://). É **recomendado** que baixe a versão **LTS** do node, por ser uma versão mais estável.

Para verificar se o node foi instalado com sucesso, abra o cmd e digite `node -v`, após isso deve aparecer a versão do node instalado, como no exemplo abaixo.

![](https://i.imgur.com/JZhDjzw.png)


**Importante: Caso você tenha instalado o Node e o comando do cmd não respondeu, tente reiniciar a máquina e testar novamente.**

## Criando o projeto
Crie um projeto pelo NPX.

`npx create-react-app --template typescript nome-projeto --use-npm`

onde:

* `npx create-react-app` é o pacote que vamos executar;
* `--template typescript` é o template Typescript para nosso projeto;
* `--use-npm` informa explicitamente que queremos usar o NPM para gerenciar os pacotes;
* e `nome-projeto` é o nome do nosso projeto.

Ao executar esse comando, será baixado e instalado todas as dependencias para que o projeto funcione sem problemas.

## Hello World

Para esse tutorial, usaremos o clássico `Hello, World!` para melhor entendimento.

Após a criação do projeto, seguimos para o arquivo **App.tsx**, localizado em nome-projeto/src/App.tsx.

Ao abrir o arquivo, modificamos o código dele para 

```
function App() {
  return (
    <div className="App">
      <header className="App-header">
        Hello world!
      </header>
    </div>
  );
}
```

Como o React utiliza das tags HTML e CSS para compor e estilizar sua UI, com essas mudanças acima, estamos modificando o conteúdo exibido da página para "Hello wolrd!". Criando assim, o nosso projeto Hello world, como mostrado abaixo.

![](https://i.imgur.com/TjiEu2c.png)

## Componentes
No React, utilizamos componentes para fazer elementos UI coesos, reutilizáveis e independentes.

Temos duas formas de declarar componentes, sendo essas por meio de classes ou funções javascript. Além disso, os componentes aceitam entradas arbitrárias (chamadas “props”) e retornam elementos React que descrevem o que deve aparecer na tela.

**Exemplos:**
* **Componentes de classe:**

```
import React from 'react'; 

class Botao extends React.Component {
  render() {
    return (
       <button className="botao">
           Botão
       </button>
    )
  }
}

export default Botao; 
```


* **Componentes de Função:**

```
function Lista(props) {
  return (
    <aside className="lista" onClick={props.onClick}>
      <h2> Estudos do dia </h2>
      <ul>
        <li>
          Olá
        </li>
        <li>
          {props.value}
        </li>
      </ul>
    </aside>
  )
}
```

## Estados
O state, em React, é onde guardamos os dados do nosso componente; porém, pensar em estados é mais antigo e não exclusivo de React, e fica mais fácil entender o state quando pensamos em ciência da computação, não somente em componentes React.

Quando trabalhamos com programação nós definimos estado o tempo todo. O estado de uma aplicação nada mais é que as informações armazenadas no nosso programa em um determinado tempo.

Ao definirmos um componente contador, em um exemplo simples, o seu estado inicial é 0, e de acordo com que vamos mudando o seu valor, estamos então alterando o estado desse componente.

Se precisar entender melhor o uso de estados no React, sugerimos a leitura do seguinte link:
https://imasters.com.br/front-end/entendendo-estado-de-componentes-com-react-na-pratica

## Executando o Projeto
Como na criação do projeto definimos o npm para gerenciar os pacotes, a execução do nosso projeto também será utilizando ele.

Logo, executamos `npm install` e depois `npm start`. 

Com o uso do framework next.js, agora utilizamos o comando `npm run dev` em vez de `npm start`

O npm automaticamente irá baixar e instalar os pacotes necessários para executar a aplicação.