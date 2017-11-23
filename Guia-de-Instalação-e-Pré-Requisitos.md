# Instalação do Framework

<br>

## Pré-Requisitos para utilização do framework

* O framework Ecom_merci foi desenvolvido e especificado para ser utilizado por aplicações desenvolvidas com o [Python 3.0](https://www.python.org/download/releases/3.0/)
* A aplicação pode ser integrada com qualquer versão python 3.X.X
* Devido a utilização desta versão do python será necessário o pip3 no ambiente de desenvolvimento
* O banco de dados SQLite é necessário para a utilizaçãodo framework
* As demais dependências necessárias para utilização do framework estão no arquivo requirements.txt e serão abordadas nos tópicos seguintes.
<br>
 
## Instalação

  Até a presente versão deste documento a instalação do framework consiste de um processo manual sem o empacotamento apropriado (considerado para uma release futura).

* Para a utilização do framework e suas dependências é necessário clonar o repositório e seguir as instruções no arquivo README para configuração do ambiente, sendo possível também a utilização de configurações personalizadas (mantendo os diretórios do Ecom_merci juntos ao diretórios da aplicação que irá consumir as serializers).
* Para instalação das dependências é necessário utilizar o comando abaixo:

```
pip3 install -r requirements/requirements.txt
```
<br>

## Futuras features e empacotamento

   Com a finalização do projeto em relação à serialização de dados e dependências em nível de código será possível fazer o empacotamento da aplicação, garantindo uma maior facilidade de instalação para os interessados e permitindo uma utilização mais coerente.