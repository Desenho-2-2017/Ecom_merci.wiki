# GOFs

## Padrões

|Padrão GOFs|Forma aplicada|Classe aplicada|Explicação|
|---|---|---|---|
|Decorator|O padrão decorator foi aplicado utilizando o padrão do Django @login_required|Aplicado na classe Users e autenticação para login e logoff.||
|Template method|O padrão template foi aplicado utilizando class based views, o padrão do python para template não é "purista" e permite sobreescrita do metodo template.| Class based views de products e users As classes|
|Facade|O django utiliza de roteamento de urls centralizados em uma fachada no arquivo urls.py(uma facade por app e uma geral do projeto)| Class based views de products e users |As requisições são centralizadas pelo servidor Django que chama a classe view mapeada para o padrão de URL.|
|Command| O padrão command foi aplicado através da utilização do componente HttpRequest do próprio Django, que encapsula um request em um objeto, sendo aplicado em todas as class based views da aplicação, mais evidenciado na view de users.  | Class based views de products e users |Quando é feita uma requisição de uma página, o django cria um objeto do tipo HttpRequest que contém os metadados sobre a requisição, carregando em seguida a view apropriada passando o HttpRequest como argumento inicial para a função da view. Cada view é responsável por retornar um objeto HttpResponse.|
|a|s|s|s|
|a|s|s|s|