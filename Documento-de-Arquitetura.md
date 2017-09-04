
# 1. Introdução

## 1.1 Finalidade

<p align = "justify">A finalidade do Documento de Arquitetura é definir um modelo arquitetural a ser aplicado no desenvolvimento de software. Tal documento serve para estabelecer decisões significativas do ponto de vista da arquitetura tomadas a respeito do projeto.

## 1.2 Escopo

<p align = "justify">Este Documento de Arquitetura explica detalhadamente o modelo de arquitetura utilizado no desenvolvimento do software Ecom_merci. A implementação das estórias de usuário do sistema a ser desenvolvido fará uso dessa arquitetura.

## 1.3 Definições, Acrônimos e Abreviações

<p align = "justify"> [[Glossário]]


## 1.4 Referências

|**ID**|**Artefato**|**Versão**|**Nome do documento**|
| :---: | --- | --- | --- |
|REF01|Documento de visão|1.0|[[Documento de Visão]]|
|REF02|Glossário|1.0|[[Glossário]]|

## 1.5 Visão Geral

Este documento está estruturado da seguinte forma:

* <p align = "justify">Introdução - Seção que visa a contextualização e visão geral do documento.
* <p align = "justify">Representação da Arquitetura - Esta seção descreve a arquitetura de software utilizada na implementação do sistema e como ela é representada.
* <p align = "justify">Metas e Restrições de Arquitetura - Esta seção descreve os objetivos cujo impacto é significativo e também agrupa as restrições aplicáveis.
* <p align = "justify">Visão Lógica - Seção que descreve as classes mais significativas na arquitetura com apoio dos diagramas de sequência e pacotes para ilustrar os relacionamentos entre as classes, pacotes e camadas. 
* <p align = "justify">Visão de implementação - Essa seção descreve a estrutura geral do modelo de implementação apoiada pelo diagrama de classes que provê uma perspectiva visual de como as classes devem ser estruturadas.

# 2. Representação da Arquitetura
[[/images/mvt.png|Representação MVT]]
<p align = "justify">

# 3. Metas e Restrições de Arquitetura 

<p align = "justify">A arquitetura adotada para esse projeto possui algumas características:

* Padrão MVT (Model View Template), utilizada pelo framework Django
* Framework Django 1.11.4 com Python3
* Sqlite como banco de dados relacional, uma vez que, durante a disciplina, o projeto não será executado em produção.
* Modularidade: o código deve ter baixo acoplamento e alta modularidade
* Manutenibilidade: o código deve ser reutilizável  

# 4 . Visão Lógica

<p align = "justify">

### **Diagrama de Pacotes**

[[/images/diagrama_pacotes.png|Diagrama de pacotes]]

[Visualize o digrama de pacotes exibido acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/diagrama_pacotes.png).

### **Diagrama de Sequências**

* **Diagrama de Manter Usuário Administrador**
[[/images/manterUsuarioAdministrador.png|Manter usuário administrador]]
[Visualize o diagrama acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/manterUsuarioAdministrador.png).

* **Diagrama de Manter Usuário**
[[/images/manterUsuario.png|Manter usuário]]
[Visualize o diagrama acima em tamanho aumentado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/manterUsuario.png).

* **Diagrama de Manter Categoria**
[[/images/manterCategorias.png|Manter categoria]]
[Visualize o diagrama acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/manterCategorias.png).

* **Diagrama de Manter Produto**
[[/images/manterProduto.png|Manter produto]]
[Visualize o diagrama acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/manterProduto.png).

* **Diagrama de Pesquisar Produto**
[[/images/pesquisaProduto.png|Pesquisar produto]]
[Visualize o diagrama acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/pesquisaProduto.png).

* **Diagrama de Realizar Compra**
[[/images/realizarCompra.png|Realizar compra]]
[Visualize o diagrama acima em tamanho ampliado](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/realizarCompra.png).

## 4.1 Visão Geral 

<p align = "justify">

# 5. Visão de Implementação

<p align = "justify">

* **Diagrama de Classes**
[[/images/diagrama_de_classes.png|Diagrama de Classes]]

[Imagem Expandida](https://raw.githubusercontent.com/wiki/Desenho-2-2017/Ecom_merci/images/diagrama_de_classes.png)
* **Diagrama de Bancos de Dados**
![BD](http://i.imgur.com/KIj0VQN.jpg)

Para uma melhor visualização acesse: [Diagrama de Banco de Dados](http://i.imgur.com/KIj0VQN.jpg)


