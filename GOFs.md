# GOFs

## Padrões

|Padrão GOFs|Forma aplicada|Classe aplicada|Explicação|
|---|---|---|---|
|Decorator|O padrão decorator foi aplicado utilizando o padrão do Django @login_required|Aplicado na classe Users e autenticação para login e logoff.||
|Template method|O padrão template foi aplicado utilizando class based views, o padrão do python para template não é "purista" e permite sobreescrita do metodo template.|Todas views|As classes|
|Facade|O django utiliza de roteamento de urls centralizados em uma fachada no arquivo urls.py(uma facade por app e uma geral do projeto)|Todas views|As requisições são centralizadas pelo servidor Django que chama a classe view mapeada para o padrão de URL.|
|Command||s|s|
|a|s|s|s|
|a|s|s|s|