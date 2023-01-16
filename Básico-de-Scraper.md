## Web Scraping Básico
### Instalação de dependências
Esse tutorial depende de dois módulos Python:
- *Requests*: cliente HTTP para realizar requisições (requer python>=3.7);
- *BeautifulSoup4*: parser de HTML e XML (requer python>=3.6);

### Configuração de ambiente
Primeiramente, é aconselhado criar um ambiente virtual python:
```sh
python -m venv .venv
```

Depois, é necessário ativá-lo:
```sh
# No Windows
.\.venv\Scripts\activate
# No linux
source venv/bin/activate
```

Então, instalamos as bibliotecas:
```sh
pip install requests beautifulsoup4
```

### Básico de Requests
Requests é uma biblioteca que permite fazer requisições e receber respostas de forma mais legível.

Algumas das funcionalidades da Requests não serão mencionadas, como autenticação, sessão, cookies etc.

#### Principais classes
A biblioteca funciona em torno das classes `requests.Request` e `requests.Response`. A biblioteca fornece uma API para utilizar facilmente apenas objetos `Response`.

Objetos `Response` podem ser criados por meio das funções:
- `requests.request(method, url, **kwargs)`: gera uma request do método HTTP especificado para a URL.
- `requests.get(url, params=None, **kwargs)`
- `requests.put(url, params=None, **kwargs)`
- `requests.post(url, params=None, **kwargs)`
- `requests.delete(url, params=None, **kwargs)`
- `requests.head(url, params=None, **kwargs)`
- `requests.options(url, params=None, **kwargs)`

Essas funções abstraem o processo de criação, envio e espera de resposta da requisição.

#### Atributos e métodos do objeto Response
O objeto response possui atributos e métodos que facilitam a recuperação de informações estruturada da resposta. Alguns dos mais importantes são:
- `content`: conteúdo em bytes;
- `encoding`: tipo de codificação usada na decodificação do conteúdo;
- `text`: conteúdo decodificado a partir de `encoding`;
- `headers`: dicionário de cabeçalhos da resposta;
- `history`: lista de objetos response da requisição;
- `status_code`: status da resposta;
- `ok`: `True` se `status_code` for menor que 400, `False` do contrário;
- `reason`: razão textual do código;
- `url`: URL final da resposta;
- `json()`: retorna um objeto JSON se o resultado for em formato JSON;

### Básico de BeautifulSoup4
BeautifulSoup4 é uma biblioteca de parser de textos no formato HTML e XML. No contexto de web scraping, a ela é alimentado o resultado obtido das `Response`.

O BS4 armazena os elementos HTML em árvores, assim como o DOM.

#### Funções básicas
O BS4 depende da classe `BeautifulSoup`, que gera a árvore DOM como estrutura de dados com algumas funções básicas:
- `BeautifulSoup.find_all()`: Método que busca o HTML todo por instâncias dos elementos buscados. Pode ser usado com vários atributos e retorna uma lista de elementos.
- `BeautifulSoup.find()`: Método que recupera apenas um elemento.

### Aplicação
Como exemplo, é feita uma aplicação para recuperar o número de issues de cada respositório na organização da disciplina.

Primeiro, importamos as dependências:
```py
import requests
from bs4 import BeautifulSoup
# Parser de URL
from requests.compat import urlparse
```

Depois, requisitamos a URL da listagem de repositórios da organização.

```py
url = 'https://github.com/orgs/ES2-UFPI/repositories'
payload = { 'sort' : 'name' }
page = requests.get(url, payload)
```

`page` é um objeto `Response` com o conteúdo da resposta da requisição GET feita. Alguns atributos podem ser extraídos:

```py
>>> page.url
'https://github.com/orgs/ES2-UFPI/repositories?sort=name'
>>> page.headers['content-type'] 
'text/html; charset=utf-8'
>>> page.encoding
'utf-8'
```

Dos cabeçalhos, e da atribuição automática, é possível saber que o `page.content` é do tipo HTML. Assim, passamos esse conteúdo para o BS4:

```py
soup = BeautifulSoup(page.content, 'html.parser')
```

Para recuperar os painéis de informações de repositório, podemos usar o `find_all`. A classe CSS de todos os painéis é `class='Box-row'`, o que pode ser usado para isolá-los:

```py
panels = soup.find_all(class_='Box-row')
```

O retorno de `find_all` é uma lista de elementos do DOM para os quais o parâmetro da pesquisa é válido. Dentro desses painéis, o elemento de texto tem tag `<a>`, que possui uma propriedade `itemprop='name codeRepository'`. Podemos aproveitar isso:

```py
# Lista de todos os elementos <a itemprop='name codeRepository'>
repo_cards = [ p_soup.find('a', itemprop='name codeRepository') for p_soup in panels ]

# Lista com o conteúdo textual desses elementos, o nome dos repositórios.
repo_names = [ rep.text.strip() for rep in repo_cards ]
```

Também é possível subir na árvore, se algum elemento for exatamente o desejado, como é o caso com o svg que representa os issues, de classe `octicon octicon-issue-opened`:

```py
# Lista dos elementos svg de issues abertos.
issues_svg = soup.find_all(class_='octicon octicon-issue-opened')
# Texto do pai imediato do conteiner do svg, que é o número de issues.
issues = [ svg.parent.text.strip() for svg in issues_svg ]
```

Com essas listas em mãos, obtemos uma listagem dos pares `(nome do repositório, número de issues)`.

```py
repo_issues = tuple(zip(repo_names, issues))
# (('Repo1', numero de issues 1),
#  ('Repo2', numero de issues 2))
# ...
# )
```

É possível obter o link da próxima página com a classe `next_page`, da propriedade `href`, usada apenas na seta de próxima página:

```py
# Retorna apenas o caminho para a próxima página ou `None`, se não houver `href`.
next_path = soup.find(class_='next_page').get('href', None)

# Funções utilitárias usadas p/ juntar a URL base e o path novo
if next_path is not None:
    _parsed = urlparse(page.url)
    nova_url = _parsed.scheme + '://' + _parsed.netloc + next_path
```

Então, é só reiniciar o processo com a nova URL:

```py
page = requests.get(nova_url)
```