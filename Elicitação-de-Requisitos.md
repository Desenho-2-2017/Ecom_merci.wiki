# 1. Gerenciamento de requisitos
<p align="justify" >

O plano de gerenciamento dos requisitos é um componente do plano de gerenciamento do projeto que descreve como os requisitos serão analisados, documentados e gerenciados. [1]
Os componentes do plano de gerenciamento dos requisitos podem incluir:
Estrutura de rastreabilidade que reflita que atributos dos requisitos serão capturados na matriz de rastreabilidade, como os requisitos serão rastreadas.[1]
Também foi definido neste documento, as técnicas de elicitação que serão usadas no projeto.
Com base teórica no PMBOK e no framework SAFe, foi definido que o gerenciamento de requisitos será feito a partir da rastreabilidade vertical de requisitos e da definição de atributos de requisitos.

## 1.1 Rastreabilidade de requisitos
<p align="justify" >

Rastreabilidade pode ser definida como a técnica utilizada para prover relacionamento entre requisitos, arquitetura e implementação final do sistema.[2]
A estratégia de rastreabilidade de requisitos tem início no nível de portfólio, onde são definidos os Temas de Investimento e os Épicos, os quais são ligados a um tema de investimento. No nível de programa a rastreabilidade é feita ao levantar as Features e vinculando-as a um Épico. A rastreabilidade no nível de time é feita junto as Estórias de usuário, conectando-as a uma Feature.

![Rastreabilidade](http://i.imgur.com/4bK6Tbf.png)


## 1.2. Estrutura dos Requisitos
### 1.2.1. Épicos
A tabela a seguir fornece como modelo de declaração de valor épico que pode ser usado para capturar, organizar e comunicar informações-chave sobre o épico.[6]

![Épicos](http://i.imgur.com/S8sWY1I.png)

### 1.2.2. Features
As Features serão descritas usando a matriz Feature x Benefício [5]

![Features](http://i.imgur.com/cmFhdAc.png)

### 1.2.3. Histórias de usuário
Estórias de usuário, tem como interesse o usuário e não o sistema. Para isso, a forma de expressão recomendada é a “voz de usuário” que é definida como:[4]

![Histórias](http://i.imgur.com/kOyLwrd.png)

## 1.3 Identificador dos requisitos
A função do identificador é auxiliar na rastreabilidade dos requisitos. Ele irá explicitar a qual outro requisito ele pertence, por exemplo a relação de uma Feature e um Épico

![Identificador](http://i.imgur.com/MOAeYGz.png)
<br><br><br>

# 2. Elicitação de Requisitos

<p align="justify" >
Elicitar significa obter o máximo de informações necessárias para o
conhecimento de um objeto. No contexto da engenharia de software, a elicitação de
requisitos é necessária para suprir a necessidade de um entendimento mais completo de o que é demandado por algum software.
Já não é segredo que uma boa elicitação de requisitos é fundamental, tendo em vista que a descrição clara
destes, envolvimento do usuário e expectativas realistas são alguns dos fatores
críticos para o sucesso do projeto.
De acordo com o guia PMBOK 5a edição, elicitação de requisitos é o processo de
determinar, documentar e gerenciar as necessidades e requisitos das partes
interessadas a fim de atender aos objetivos do projeto. O principal benefício deste
processo é o fornecimento da base para definição e gerenciamento do escopo do
projeto, incluindo o escopo do produto.
As técnicas de elicitação de requisitos envolvem não só o levantamento de requisitos
bem como identificar os fatos que compõem cada um deles e os problemas que devem
ser solucionados. A seguir serão apresentadas as técnicas de elicitação utilizadas no projeto.
</p><br><br>

## 2.1 Questionário
<p align = "justify" >
A elaboração de um questionário contendo perguntas bem selecionadas é uma das técnicas utilizadas na elicitação de requisitos para o desenvolvimento de um projeto de software. Para obter sucesso na utilização dessa técnica devem ser desenvolvidas questões que revelam os interesses dos participantes, além de auxiliar na identificação do perfil do público alvo que deseja-se alcançar por meio de um projeto.
Neste projeto, foi aplicado um <a href="https://docs.google.com/forms/d/e/1FAIpQLSeodOObqhe8Gy6c6O5IapZbsp-7g9bMDr2iyycAfmzrCFdVaw/viewform"> formulário </a> com cinco perguntas a 139 pessoas. Podemos observar os resultado a seguir:
</p><br>

![](http://i.imgur.com/xP77laQ.png)
<p align = "justify" >
Esta pergunta teve como objetivo averiguar por onde os cliente costumam geralmente comprar seus produtos. De acordo com as respostas, podemos assegurar que o mercado do e-commerce é uma área promissora e uma demanda necessária, afinal, quase metade dos participantes costumam utilizá-los.
</p><br>

![](http://i.imgur.com/18gws8F.png)
<p align = "justify" >
Os resultados desta pergunta não foi exatamente condizente com o resultado acima, afinal, de acordo com a ultima pergunta quase metade dos participantes costumam comprar em lojas virtuais. Esta divergência pode ter sido causada pelo fato das duas opções escalarem de "Sempre", uma opção muito excludente, para "Às vezes". Assim, se houvesse uma opção intermediaria como "Frequentemente", os resultados poderiam corroborar com a primeira pergunta.
</p><br>

![](http://i.imgur.com/oU62sV5.png)
<p align = "justify" >
Esta pergunta possuía como objetivo definir os principais grupos de produtos procurados pelos clientes e podemos concluir que são roupas, sapatos e eletrônicos. Mas também devemos salientar a variedade de tipos produtos que são procurados, este fato fortaleceu o viés de que uma aplicação que permitisse o administrador definir o grupo de produtos que seu site irá fornecer é muito útil para torná-lo competitivo no mercado.
</p><br>

![](http://i.imgur.com/BGtCLHc.png)
<p align = "justify" >
Preocupação com segurança foi um problema para vários usuários adentrarem o nicho das compras online, assim esta pergunta tinha como objetivo saber se este ainda é um problema vigente. Assim, as aplicação deverá remediar ao máximo esta adversidade.
</p><br>

![](http://i.imgur.com/wdJjCqS.png)
<p align = "justify" >
Para qualquer empreendimento de sucesso, é necessário conhecer o seu público alvo. Esta pergunta pode mostrar que a maior parte das pessoas que tem interesse em compras online se encontra na faixa etária entre 20 e 29 anos. Sendo assim, a aplicação deverá ter um enfoque nesta clientela.
</p>
<br><br>


## 2.1. Engenharia Reversa
<p align = "justify" >
A Engenharia Reversa é uma atividade que trabalha com um produto existente (um software, uma peça mecânica, uma placa de computador, etc.) tentando entender como este produto funciona, o que ele faz exatamente e como ele se comporta em todas as circunstâncias. A engenharia reversa de software consiste em analisar um determinado sistema para criar representações do próprio em um nível mais alto de abstração coletando suas Features.
No âmbito do projeto, foram utilizados vários e-commerces famosos (tais como Best Buy, Nike, Ali Express, Alibab, Apple e ect). O processo para identificar as features ocorreu de maneira similar em todos, consistindo em alguns passos:
</p>

> - Como usuário não cadastrado, explorar o máximo de funções do site (navegação, pesquisa, informações do produto).
> - Cadastrar-se.
> - Como usuário cadastrado, explorar as demais funcionalidade apresentadas (caso existissem).
> - Simular a procura de um produto específico e sua compra.

<p align = "justify" >
Desta maneira, pudemos constatar as funcionalidade mais e menos interessantes para o perfil da nossa aplicação. Após este período de análise, foi feita uma reunião em grupo para decidir quais desta funcionalidades seriam realmente adicionadas ao escopo do nosso projeto.
Como resultado, pudemos obter os [[épicos|Epics]] e as [[features|Features]].
</p>
<br><br>

## 3. Bibliografia
#### [1] Project Management Institute. PMBOK 5a Edição. 2013.

#### [2] Edwards, M. & Howell, S., “A methodology for system requirements specification and traceability for large real-time complex systems”, technical report, U.S. Naval Surface Warfare Center-Dahlgren Division, Dahlgren, Va., 1991.

#### [3](Pohl e Rupp (2011))

#### [4] SAFe - http://www.scaledagileframework.com/story

#### [5] SAFe - http://www.scaledagileframework.com/features-and-capabilities/
#### [6] SAFe - http://www.scaledagileframework.com/epic/


#### [7] Engenharia Reversa - http://www2.ic.uff.br/~otton/graduacao/informaticaI/apresentacoes/eng_reversa.pdf

