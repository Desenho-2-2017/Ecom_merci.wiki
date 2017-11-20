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

### 2.1 Gerenciamento de usuários  
### 2.2 Gerenciamento de produtos  
### 2.3 Gerenciamento de compras  
