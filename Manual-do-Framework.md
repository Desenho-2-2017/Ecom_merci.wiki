## Sumário
<br>

##### [1. Instalação](#1-instalação-1)
>###### [1.1 Dependências](#11-dependências-1)
>###### [1.2 Configurando o VirtualEnv](#12-configurando-o-virtualenv-1)
>>###### [1.2.1 Configurando o seu ambiente](#121-configurando-o-seu-ambiente-1)
>>###### [1.2.2 Clonando o Repositório](#122-clonando-o-repositório-1)
>>###### [1.2.3 Criando um VirtualEnv](#123-criando-um-virtualenv-1)

>###### [1.3 Configurando seu Projeto](#13-configurando-seu-projeto-1)
>>###### [1.3.1 Gerando sua SECRET_KEY ](#131-gerando-sua-secret_key)

##### [2. Serviços](#2-serviços-1)
>###### [2.1 Gerenciamento de usuários](#21-gerenciamento-de-usuários-1)
>###### [2.2 Gerenciamento de produtos](#22-gerenciamento-de-produtos-1)
>###### [2.3 Gerenciamento de compras](#23-gerenciamento-de-compras-1)

---

## 1. Instalação   

Para instalar o Framework em sua máquina será necessário realizar a seguinte configuração de ambiente :  

### 1.1 Dependências  
<br>

* python3  
* [virtualenv](https://virtualenv.pypa.io/en/stable/)  
* [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/)  

<br>

### 1.2 Configurando o VirtualEnv  
Tenha as Dependências citadas acima instaladas na sua máquina.  

Siga as instruções de instalação do virtualenvwrapper [neste link](https://virtualenvwrapper.readthedocs.io/en/latest/).  

#### 1.2.1 Configurando o seu ambiente  
Adicione as seguintes linhas no arquivo ~/.bashrc  
```
export WORKON_HOME=$HOME/.virtualenvs  
mkdir -p $WORKON_HOME  
source /usr/local/bin/virtualenvwrapper.sh  

export PROJECT_HOME=$HOME/workspace  
mkdir -p $PROJECT_HOME  
```  
#### 1.2.2 Clonando o Repositório  
Clone o repositório na pasta ```$PROJECT_HOME```  

```
cd $PROJECT_HOME  
git clone git@github.com:Desenho-2-2017/Ecom_merci.git  
```  

#### 1.2.3 Criando um VirtualEnv  
```  
mkvirtualenv -p python3 -a <project_path> -r requirements/requirements.txt <virtual_env_name>
```  

Exemplo:  
```
mkvirtualenv -p python3 -a Ecom_merci -r requirements/requirements.txt eco
```  

### 1.3 Configurando seu Projeto  
Crie um arquivo .env em Ecom_merci/ecom_merci/ com as seguintes configurações:  

```
SECRET_KEY=blablakey
DEBUG = True
```  

#### 1.3.1 Gerando sua SECRET_KEY  

```
python manage.py generate_secret_key
```  
Copie o output do comando para a linha SECRET_KEY do seu arquivo .env  

<br>

## 2. Serviços  

O Django rest API oferece ao usuário 6 métodos de acesso a cada uma das funconalidades desenvolvidas.
O métodos são os seguintes:

```
GET
```
Retorna um JSON com a lista de dados solicitados.
```
POST
```
Recebe um JSON com os dados necessários e retorna um JSON caso a operação seja bem sucedida.
```
DELETE{ID}
```
Recebe o ID do dado a ser deletado.
```
GET{ID}
```
Recebe o ID do dado a ser solicitado e retorna a estrutura de dados desejada.
```
PATCH{ID}
```
Recebe o ID do objeto a ser modificado e uma lista de atributos a serem modificados.
```
PUT{ID}
```
Recebe o ID do objeto a ser modificado e uma lista dos atributos _obrigatórios_ a serem modificados.

Os detalhes de uso dos metodos estão descritos por funcionalidade na ferramenta Swagger que pode ser acessada a partir da url ```seuserver.com/docs/```, ou rodando em servidor local a partir da url ```localhost:8000/docs```.
Para acessar os dados de cada um dos serviços é simples, basta clicar no serviço desejado. O video-tutorial a seguir demostra como acessar as funcionalidades a partir do swagger: 

[![video_explicativo](https://img.youtube.com/vi/rklgJCKr8E4/0.jpg)](https://www.youtube.com/watch?v=rklgJCKr8E4)

Para acessar todos os serviços, exceto o de gerenciamento de usuários, você precisará estar autenticado(_logado_) em uma conta _super_. Para criar um _super_user_ é necessário estar no terminal na pasta do projeto e digitar o seguinte comando:
```
python3 manage.py createsuperuser
```
A seguir é só prencher os dados de ```username```, ```email_address```, ```password``` e ```password(again)```.

[[images/superuser.png|SuperUser]]

Os serviços oferecidos pelo nosso framework estão listados a seguir:

### 2.1 Gerenciamento de usuários  

A funcionalidade de gerenciamento de usuário conta com 3 classes, ```customer_user```, ```credit_cards``` e ```shipping_addresses```.


* Customer User:

Url de acesso no Swagger:
``docs/#/customer_users``

[[images/user.png|User]]

* Credit Cards:

Url de acesso no Swagger:
``docs/#/credit_cards``

[[images/credit_cards.png|CreditCards]]

* Shipping Addresses:

Url de acesso no Swagger:
``docs/#/shipping_addresses``

[[images/shipping_addresses.png|ShippingAddresses]]

### 2.2 Gerenciamento de produtos  

A funcionalidade de gerenciamento de produtos conta com 2 CRUDs, um de ```products``` em si, e um de ```product_categories```.

Produtos:

Url de acesso no Swagger:
``docs/#/products``

[[images/products.png|Products]]

Categorias:

Url de acesso no Swagger:
``docs/#/categories``

[[images/categories.png|Categories]]

### 2.3 Gerenciamento de compras  

A funcionalidade de gerenciamento de compras conta com 2 classes, a classe de ``cart`` e ``item``.

* Cart

Url de acesso no Swagger:
``docs/#/cart``

[[images/cart.png|Cart]]

* Item

Url de acesso no Swagger:
``docs/#/item``

[[images/item.png|Item]]
