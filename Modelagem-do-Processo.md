## Metodologia

<p align = "justify">O SAFE (Scaled Agile Framework) é um framework escalável que utiliza metodologias ágeis. Dividido em três níveis, Portfólio, Programa e Time, tende a ser leve, adaptativo e flexível, diante das necessidades do projeto. 
<p align = "justify">O nível de Portfólio abrange o contexto de mais alto nível com atuação na esfera de negócios, definição de épicos, que indicam valores e tomadas de decisões que direcionarão o projeto como um todo. Alguns artefatos são gerados, como o Product Backlog, Epic Backlog e Documento de Visão.
<p align = "justify">O nível de Programa recebe como insumo as decisões de negócio, em especial os épicos definidos no nível de Portfólio. São definidas as features e planejado o Plano de Incremento (PI), que provoca a movimentação e adaptação em torno dos valores entregáveis em cada iteração. Alguns artefatos característicos desse nível são o Program Backlog e Roadmap.
<p align = "justify">O nível de Time, formado pela equipe de desenvolvimento, geralmente organizado pelo Scrum, recebe do nível de programa as Features definidas para a iteração do PI que então são divididas em User Stories e pontuadas pelo time para serem desenvolvidas em uma iteração de tempo curto, chamada de Sprint. O Product Backlog e Sprint Backlog são artefatos comumente gerados nessa etapa.
<p align = "justify">A partir de uma análise geral dessas principais atividades, o grupo de Desenho responsável pela elaboração do Ecom-merci, observou a falta de enfoque do SAFE diante das definições arquiteturais, que costumam ser mais valorizadas em metodologias tradicionais, por exemplo o RUP, o que promove uma reflexão mais cuidadosa e com tendência a ser mais madura dentro da temática. Assim, o Documento de Arquitetura foi adicionado na definição das tarefas a serem seguidas nesse projeto, bem como alguns tópicos, como Diagrama de Classes e Diagrama de Sequências, que serão descritos no Documento de Visão conforme andamento.
A seguir será exibida a modelagem do processo para o desenvolvimento desse projeto voltado para a disciplina de Desenho de Software.

## Modelagem do Processo

![Modelagem](http://i.imgur.com/iacd3TI.png)

Para visualizar melhor a modelagem do processo, acesse a versão ampliada: [Imagem ampliada]( https://camo.githubusercontent.com/8f065ed5168aaa08fad7fa8d7ae8cc0b465ead95/687474703a2f2f692e696d6775722e636f6d2f696163643354492e706e67 "Modelagem do processo")

> **Observação:**
> O subprocesso Gerenciar Mudança, representado na Modelagem do Processo com o ícone ![ícone[1]](http://i.imgur.com/Cn4fvXJ.png) indica, de acordo com o BPMN 2.0, que o subprocesso é um evento que pode ser ativado em qualquer momento do processo. Vide [BPMN 2.0](http://www.omg.org/spec/BPMN/2.0/).

## Descrição das atividades

### Identificar situação problema
<p align = "justify">O domínio foi estudado e compreendido. Nessa etapa, pretende-se identificar o problema, a partir de sua causa raíz.

**Artefato de saída:** Documento de visão com Diagrama de Fishbone.

### Identificação dos evolvidos
<p align = "justify">Identificar os envolvidos continua a identificação do problema. Nessa etapa, busca-se compreender as necessidades e conhecer cada stakeholder e a forma com que interage com o domínio.

**Artefato de saída:** Documento de visão, com adição de Rich Picture e identificação das personas.

### Identificar épicos
<p align = "justify">Identificar a partir do tema de investimento e da situação problema, os seguimentos dos épicos para o projeto.
 
**Artefato de saída:** Documento de visão, com Epic Backlog.

### Selecionar e detalhar épicos
<p align = "justify">Acontece o detalhamento dos épicos, com a identificação dos requisitos não funcionais. 

**Artefato de saída:** Documento de visão, com Epic Backlog.

### Identificar features
<p align = "justify">A partir dos épicos detalhados são identificadas as features de cada um.

**Artefato de saída:** Documento de arquitetura.

### Priorizar features
<p align = "justify">As features já identificadas são detalhadas. Alguns diagramas são feitos para obter melhor detalhamentos dessas features.

**Artefato de saída:** Backlog do programa.

### Revisar requisitos não funcionais
<p align = "justify">Os requisitos não funcionais já foram previamente identificados com o detalhamento dos épicos. Após o detalhamento e entendimento das features, ocorre a revisão desses requisitos.

**Artefato de saída:** Documento de visão.

### Planejar incrementos
<p align = "justify">Ocorre a organização das features e sincronização entre features e user stories, que serão detalhadas mais a frente.

**Artefato de saída:** Roadmap.

### Detalhar User Stories
<p align = "justify">A partir das features detalhadas e priorizadas, as User Stories são detalhadas pelo usuário.

**Artefato de saída:** Backlog do produto.

### Priorizar e estimar User Stories
<p align = "justify">Conforme critério de negócio da sprint, as User Stories são priorizadas e estimadas pelo time de desenvolvimento.

### Planejar Sprint
<p align = "justify">As User Stories são planejadas para a Sprint.

**Artefato de saída:**Sprint backlog.

### Executar Sprint
<p align = "justify"> O desenvolvimento das Users Stories é realizado pelo time de desenvolvimento.

### Revisar Sprint
<p align = "justify">Os pontos concluídos na sprint são verificados e assim ocorre a atualização do Backlog do produto, do roadmap.

## Subprocesso Gerenciar Mudança

![GerenciarMudanca](http://i.imgur.com/Jq2NUy4.png)

Para visualizar melhor o subprocesso, acesse a versão ampliada da imagem:
[Imagem ampliada](https://camo.githubusercontent.com/b7eac50a550b92cbaa5183023bed04b3b099a0a8/687474703a2f2f692e696d6775722e636f6d2f4a71324e5579342e706e67 "Gerenciar Mudança")

## Descrição das atividades

### Analisar trabalho realizado
<p align = "justify">É avaliada a origem da mudança.

**Artefato de entrada:** A mudança identificada
### Analisar mudança
<p align = "justify">É verificada a necessidade real de aplicar a mudança e em quais artefatos ela se aplica.

### Atualizar artefato
<p align = "justify">O artefato que será alterado é atualizado.

**Artefato de saída:**Artefato atualizado.

>Conheça mais sobre o 
[SAFE](https://www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf)
e o 
[RUP](https://www.ibm.com/developerworks/rational/library/content/03July/1000/1251/1251_bestpractices_TP026B.pdf)!
