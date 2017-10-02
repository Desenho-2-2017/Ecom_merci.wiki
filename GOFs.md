# GOFs

## Padrões

|Padrão GOFs|Forma aplicada|Classe aplicada|Explicação|
|---|---|---|---|
|Decorator |O padrão decorator foi aplicado através da criação do método auth_view_decorator nas views de users, que serve para aplicação do mesmo e para despachar a view. Com a criação do método e a importação do method_decorator das bibliotecas do próprio django foi possível utilizar o @login_required para adicionar comportamento as funções em tempo de execução, exigindo o login.  |CustomerUserDelectionView, CustomerUserUpdateView, CustomerUserDetailView, LogoutView|O decorator foi utilizado para extender as funcionalidades com um wrapper sem a necessidade de subclasses |
|Template method|O padrão template foi aplicado utilizando class based views, o padrão do python para template não é "purista" e permite sobreescrita do metodo template.| Class based views de products e users | O metodo as_view() presente em todas as class based views (filhas da classe View)|
|Facade|O django utiliza de roteamento de urls centralizados em uma fachada no arquivo urls.py (uma facade por app e uma geral do projeto)| Class based views de products e users |As requisições são centralizadas pelo servidor Django que chama a classe view mapeada para o padrão de URL.
|Command| O padrão command foi aplicado através da utilização do componente HttpRequest do próprio Django, que encapsula um request em um objeto, sendo aplicado em todas as class based views da aplicação e evidenciado na view de users.  | Class based views de products e users |Quando é feita uma requisição de uma página, o django cria um objeto do tipo HttpRequest que contém os metadados sobre a requisição, carregando em seguida a view apropriada passando o HttpRequest como argumento inicial para a função da view. Cada view é responsável por retornar um objeto HttpResponse.|

## Exemplos de Implementação de GoFs (Diagramas) 

### Command  
![](https://i.imgur.com/72mw8gR.jpg)

[Imagem ampliada](https://camo.githubusercontent.com/93648d067cd9161c61d7a1141cec41ea1037fa72/68747470733a2f2f692e696d6775722e636f6d2f37326d773867522e6a7067)

### Template Method
![](https://i.imgur.com/MVYt1cp.jpg?1)

[Imagem ampliada](https://camo.githubusercontent.com/aefa1f5d96e97c536e42ef803e4087207b1aec3d/68747470733a2f2f692e696d6775722e636f6d2f4d5659743163702e6a70673f31)