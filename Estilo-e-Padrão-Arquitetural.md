## Estilo arquitetural N-Camadas  

O estilo arquitetural adotado foi o N-camadas, o qual organiza o sistema em um conjunto de camadas, onde cada uma fornece um conjunto de serviços. Quando uma camada é alterada normalmente,a camada adjunta é afetada.  

## Padrão arquitetural MVC  

![arquitetura mvc](https://arquivo.devmedia.com.br/artigos/Joel_Rodrigues/Guias/guia-aspnet-mvc-1.png)

Um Padrão Arquitetural que separa estruturalmente o projeto do software em três partes:  

* Model;  
* View;  
* Controller.  

###  Model (Modelo)  

Responsável por:

* Representar as classes de domínio;
* Interação com o banco de dados.

### Controller (Controladora)

Responsável por:
* Receber requisições dos usuários;
* Processar requisições;
* Controlar models e views relacionadas.

### View (Visão)

Responsável por:

* Exibe as funcionalidades implementadas ao usuário utilizando-se um design de interação 
