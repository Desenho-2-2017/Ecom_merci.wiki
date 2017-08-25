## Sumário
___

>#### [1. Introdução](#introducao)

>#### [2. Visão Geral](#visao)

>#### [3. Propósito](#proposito)

>#### [4. Problema](#problema)

>#### [5. Descrição das Partes Envolvidas](#envolvidos)

>#### [6. Descrição do escopo](#descricaoEscopo)
>##### [6.1 Escopo](#escopo)
>##### [6.2 Resumo das capacidades](#capacidades)
>##### [6.3 Matriz de Features e benefícios](#fab)

>#### [7. Requisitos não funcionais](#rnf)
___

<br>

<h3 name="introducao"> 1. Introdução

<p align = "justify">Este artefato apresenta as justificativas para o desenvolvimento da aplicação Web Ecom_merci, auxiliando na compreensão do contexto em que a aplicação está inserida, assim como os objetivos e metas que a equipe da disciplina de Desenho de Software procura alcançar com o desenvolvimento deste sistema. Além destas descrições do sistema, serão apresentados esquemas e diagramas que garantem a visibilidade do funcionamento e de certas características do sistema para a equipe, permitindo que os mesmos possam trabalhar de uma maneira produtiva e sincronizada.</p>
<br>

<h3 name="visao"> 2. Visão Geral

<p align = "justify">O e-commerce é uma modalidade de comércio que realiza suas transações financeiras por meio de dispositivos e plataformas eletrônicas, como computadores e celulares, permitindo que os consumidores possam adquirir diversos produtos ou serviços.</p>
<p align = "justify">O objetivo do Ecom_merci  é a criação de uma ferramenta voltada para o mercado virtual que ajudará empreendedores a criar de forma mais simplificada seus WebApps em formato de e-commerce, fornecendo uma forma dinâmica de categorização de seus produtos.</p>
<br>

<h3 name="proposito"> 3. Propósito

<p align = "justify">Um dos principais objetivos da construção do sistema Ecom_merci é oferecer um sistema capaz de se adaptar à diferentes contextos de aplicações Web voltadas para o comércio eletrônico, servindo como base para a constução de sistemas que contribuem para a remoção das barreiras de tempo e distância no comércio.  
Para explicar melhor a proposta da nossa aplicação e esclarecer possíveis questionamentos foi utilizada a planilha [[5W2H|Quadro 5W2H]], permitindo registrar um certo fluxo de trabalho de maneira sistemática e organizada, prevenindo contra desentendimentos na comunicação. Abaixo temos as questões que respondidas por ele:

* **What (o que será feito?)** 
* **Why (por que será feito?)**
* **Where (onde será feito?)**
* **When (quando?)** 
* **Who (por quem será feito?)**
* **How (como será feito?)**
* **How much (quanto vai custar?)**

<br>

<h3 name="problema"> 4. Problema

<p align = "justify">É visado cada vez mais entre empresários expandir seus negócios e aumentar o tamanho de sua clientela, afinal o mercado esta cada vez mais competitivo, seja ele físico ou virtual. Assim, o Ecom_merci tem como finalidade desenvolver uma aplicação que atenda este nicho específico de empresários que visam expandir seu alcance. Terá como foco também auxiliar na organização de seus produtos.
<p align = "justify">Para a identificação do principal problema relacionado ao comércio que o sistema procura resolver foi utilizado o diagrama de Ishikawa, mais comumente nomeado diagrama de Fishbones. Inspecionando as diversas causas e efeitos foi possível determinar os principais motivos que podem contribuir para problemas na compra ou procura de um produto em lojas físicas.</p>

|Tipo      | Descrição | 
| --       |    --     |
| Problema | Dificuldade para realização de compras |
| Afeta    | Empreendedores e consumidores |  
| Impacto  | Limitação do comércio |  
| Solução  | Sistema E-commerce adaptável para as mais diversas situações de comércio | 

<br>

#### Diagrama de Fishbones

![fishbones](http://i.imgur.com/RwDVu0T.png)

[Ampliar imagem](https://camo.githubusercontent.com/1b0a170a5fdd342cad7f99187a892bd20da38c0f/687474703a2f2f692e696d6775722e636f6d2f527744567530542e706e67)

<br>

<h3 name="envolvidos"> 5. Descrição das Partes Envolvidas

<p align = "justify">O foco do projeto é em dois tipos de usuários: um deles é o administrador, ou seja, o dono do sistema. Este é responsável por gerenciar todos os aspectos da aplicação.</p>
<p align = "justify">Outro foco é o usuário cadastrado, este é o alvo da aplicação pois será o público alvo e consumidor dos produtos.
Há também o usuário não cadastrado, o qual poderá apenas visualizar os produtos e se cadastrar.</p>

| Nome      | Descrição | Responsabilidade | Envolvido | 
|   --      |     --    |        --        |      --   |        
| Admin     |  Usuário primário do sistema       | Visualização de certas informações de usuário, gerenciamento dos produtos cadastrados no sistema, categorias e de outros usuários da aplicação | Desenvolvedores do sistema e empregados | 
| Usuário padrão | Usuário primário do sistema   | Cadastro no sistema, atualização de seus dados pessoais, consulta e filtragem de produtos no sistema e gerenciamento de compras de produtos | Clientes e Interessados |
<br>

<h3 name="descricaoEscopo"> 6. Descrição do escopo

<h4 name="escopo"> 6.1 Escopo

<p align = "justify">O Ecom_merci permite ao administrador gerir usuários e seus produtos, assim como organizá-los da forma desejada. Permite também a realização da compras online fornecendo conforto ao usuário.</p>

<br>

<h4 name="capacidades"> 6.2 Resumo das Capacidades
<p align = "justify">O administrador do sustema poderá fazer gestão de usuários, cadastro e gerência de produtos e criação dinâmica de categorias para enquadrar seus produtos.
Em relação ao cliente, permitirá que ele pesquise produtos, escolha-os, favorite-os, dê feedbacks e adquira os produtos desejados.
<br></br>

**Recursos gerais:**
- Sistema de autenticação
- Gerenciamento de perfil
- Gerenciamento de produtos
- Gerenciamento de compras
- Pesquisa e filtragem de produtos 

<br>

<h4 name="fab"> 6.3 Matriz de Features e benefícios (FAB)

|           Feature          | Hipótese de benefício | 
|           --               |     --                |  
| Manter Usuários            | Esta feature irá permitir que o usuário comum possa utilizar todos os recursos da aplicação.                 |
| Manter Produto             | Para o usuário administrador, a feature irá auxiliar para que consiga gerenciar os produtos na aplicação.  |  
| Manter Categorias          | Para o usuário administrador, a feature irá ajudar na organização de seus produtos, além de melhorar a apresentação para o usuário. | 
| Feedback do produto        | Para o usuário, a feature  irá possibilitar que o mesmo dê/leia feedbacks sobre os produtos, ajudando na sua decisão de compras. |
| Favoritar Produtos         | Para o usuário, a feature irá facilitar o acesso do usuário aos produtos que mais lhe interessam.            |
| Pesquisar Produtos         | Para o usuário, a feature irá auxiliar a navegação do usuário pelo site.       |
| Manter Carrinho de compras | Para o usuário, a feature irá auxiliar a gerenciar os produtos escolhidos para a compra.                    |   
| Pagamento                  | Para o usuário, a feature irá prover maneiras práticas e rápidas de pagamento. |
| Manter informações de pagamento | Para o usuário administrador, a feature  irá ajudar os usuários em compras futuras                    |

<br>

<h3 name="rnf"> 7. Requisitos Não funcionais

<p align = "justify">
Requisitos não funcionais, ou requisitos de qualidade, são responsáveis por assegurar como o sistema está realizando suas funcionalidades.
Descrevem atributos do sistema como segurança, confiabilidade, manutenibilidade, escalabilidade e usabilidade. Podem conter também restrições no design do sistema. São associados a todos os níveis do projeto, e este deve ser sempre revisado para assegurar que estes requisitos sejam cumpridos.
Os requisitos especificados podem ser encontrados [[aqui|Requisitos não Funcionais]].
</p>

<br>

    