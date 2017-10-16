## 1. Introdução

### 1.1 Objetivo do guia de estilo

A finalidade do presente guia de estilo é documentar como os elementos de interface e design devem ser estruturados no software Ecom-merci. Deve alinhar os desenvolvedores ao que foi previamente decidido com relação ao design do site.

### 1.2 Organização e conteúdo do guia de estilo

O guia de estilo está organizado em tópicos e está estruturado da seguinte forma:

* Introdução;
* Resultado de análise;
* Elemento de interface;
* Elemento de interação;
* Elemento de ação;
* Vocabulário e padrões.


### 1.3 Como utilizar o guia    
    
O guia estará disponível no repositório do projeto em [Guia de Estilo - Interface](https://github.com/Desenho-2-2017/Ecom_merci/wiki/Guia-de-Estilo---Interface) para livre consulta.

### 1.4 Como manter o guia

As definições presentes no guia devem ser observadas. Caso haja mudanças relacionadas às decisões tomadas com relação ao design o guia deve ser atualizado.

## 2. Resultados da análise

### 2.1 Descrição do ambiente de trabalho do usuário

O usuário irá interagir com a interface gráfica do site, de modo a acessá-lo através de um navegador web, seja ele mobile ou desktop. Essa interface deve ser fácil de aprender e lembrar, consistente e segura. Isso proporcionará uma experiência agradável ao usuário durante a interação. 

## 3. Elementos de interface

### 3.1 Disposição Espacial e Grid

A disposição dos elementos no site devem obedecer o seguinte sistema básico de Grid:


![Disposição do site](https://i.imgur.com/2N4gSsF.jpg)

### 3.2 Tipografia

A fonte padrão do Material Design usada é a Roboto. Deve se utilizar a versão mais recente da fonte Roboto Google, que vem com cinco diferentes larguras: 100, 300, 400, 500, 600.

![Fonte Roboto](https://material-design.storage.googleapis.com/publish/v_2/material_ext_publish/0Bx4BSt6jniD7SW9CUzR4MnRpOTg/style_typography_roboto1.png)
 
### 3.3 Símbolos não tipográficos

Pode se utilizar ícones dentro os 932 Material Design Icons disponibilizados pela Google. Exemplos:

![Icons](https://i.imgur.com/JRZ5N7o.png?1)
  
### 3.4 Cores

A paleta de cores a seguir deve ser respeitada no desenvolvimento da interface. As cores escolhidas oferecem o melhor contraste, proporcionando um ambiente agradável visualmente ao usuário e design minimalista. 

![Paleta de cores](https://i.imgur.com/q4XAAde.jpg?1)

A ferramenta ColorA11y, extenção do navegador Google Chrome, deve ser utilizada para avaliar se a página possui bom contraste. Pode-se acessá-la por meio do atalho Ctrl + Shift + I (Inspecionar) e com a extensão devidamente instalada será possível selecioná-la como ferramenta de inspeção.

A proporção de contraste varia de 1 a 21 (muitas vezes escrito como 1:1 para 21:1), onde números crescentes significam maior contraste. As cores escolhidas por nossa paleta de cores, preto e branco, possuem o maior contraste possível.

Exemplo:

![Contraste](https://i.imgur.com/nu49Rvx.png?1)

### 3.5 Animações

As animações devem proporcionar dinamismo a página, sem poluí-la. 

## 4. Elementos de interação

### 4.1. Estilos de interação

O idioma adotado aos textos presentes no conteúdo do site será o PT-BR (língua portuguesa brasileira), respeitando sua norma culta. Além disso, deve-se incluir ícones para tornar as funcionalidades fáceis de serem executadas.

### 4.2. Aceleradores (teclas de atalho)

O ícone e texto relacionados ao logotipo do site devem levar o usuário à página inicial.

## 5. Elementos de ação

### 5.1. Preenchimento de campos

O preenchimento dos campos deve ser facilitado por meio de descrição de qual entrada deve ser inserida acima de cada campo, e se possível a disponibilização de uma máscara de dados para indicar o formato do campo.  Para campos com domínio previamente conhecidos devem ser utilizados facilitadores, tais como selecionadores do tipo Combo Box, Radio Button, entre outros.

### 5.2. Seleção

A seleção se dará por clique simples. Caso o elemento seja um clicável ele deve direcionar o usuário a uma página específica ou outro elemento do site. 

## 6. Vocabulários e padrões

### 6.1. Terminologia

A aplicação adotará os seguinte termos recorrentes:

* Produtos: Refere-se aos elementos que serão comercializados no site;
* Categorias: Refere-se ao acervo de produtos disponíveis;
* Carrinho: Refere-se ao armazenamento de produtos em uma determinada página enquanto o processo de compra não possui o estado concluído, para que o usuário possa consultar o preço total de sua possível compra e agrupar os produtos que intenciona adquirir.
