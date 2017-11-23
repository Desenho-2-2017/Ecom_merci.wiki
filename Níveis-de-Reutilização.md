
## Reutilização de Requisitos

<p align = "justify">Através da atividade da análise de requisitos foi possível manter a rastreabilidade necessária para a fase de especialização da aplicação em um framework. Os artefatos de (requisitos)[https://github.com/Desenho-2-2017/Ecom_merci/wiki/Elicita%C3%A7%C3%A3o-de-Requisitos] produzidos na fase de análise permitiram que a equipe do projeto pudesse reaproveitá-los, utilizando como apoio na fase de identificação das features fornecidas pelo framework. Através da identificação de problemas e necessidades comuns de uma aplicação e-commerce foi possível elaborar uma solução reutilizável para sistemas pertencentes a esse contexto, sendo de extrema importância para identificação das abstrações e elementos em comum durante a análise de domínio no desenvolvimento do framework.

<p align = "justify">Explorando o conceito de que sistemas de um mesmo domínio de aplicação são similares e, de que certas características são comuns a algumas abordagens, foi possível utilizar a parametrização para utilização de requisitos mais genéricos ligados às atividades de um e-commerce, sem se atentar aos detalhes de um contexto de venda específico.

<p align = "justify">Com o reaproveitamento dos requisitos foram reduzidos os tempos de desenvolvimento e testes, permitindo uma maior produtividade por parte da equipe. Os requisitos padronizados e declarados como úteis para solução de problemas em diversas situações estão listados abaixo com suas respectivas justificativas: 

* Operações Básicas (Criar, Consultar, Atualizar e Deletar) - Comuns à diferentes aplicações, utilizados de maneira similar e com poucas adaptações
* Autenticação

As técnicas de reutilização de requisitos utilizadas foram:
* Analogia entre sistemas de software
* Reutilização de componentes de casos de uso

Os requisitos especificados para o framework e listados abaixo foram identificados à partir da análise de domínio de softwares de contexto semelhantes, assim como a própria aplicação especificada para o primeiro trabalho desenvolvido na disciplina. 

|Identificação do Requisito| Descrição | Prioridade |Notas|
|--|--|--|--|
|RF01|O framework deve fornecer a serialização de dados das models para facilitar e fornecer suporte à construção de aplicações no contexto de um e-commerce |Alta|--|
|RF02|O framework deve permitir o gerenciamento de usuários |Alta|--|
|RF03|O framework deve fornecer recursos para autenticação de usuários | Alta |--|
|RF04|O framework deve fornecer recursos para gerenciamento de produtos e categorias | Alta |--|
|RF05|O framework deve fornecer recursos para gerenciamento de opções de pagamentos | Alta |--|
|RF05|O framework deve fornecer recursos para gerenciamento de carrinho de compra | Alta |--|






<br>

## Serviço

* O framework Ecom_merci possui uma das formas comuns de reutilização, que é a arquitetura REST service. A utilização do Django Rest fornece diversas vantagens como as políticas de autenticação, [serialização de dados]() e customização, além das principais vantagens de comunicação interna fornecidas por essa arquitetura. A imagem abaixo é uma abstração desse serviço e da comunicação HTTP realizada, onde apenas o comportamento dos componentes é tratado sem imposição de restrições de formato para as mensagens enviadas.

![Rest Framework](https://i.imgur.com/IdLD5L8.jpg)

* Com o serviço REST é possível adotar qualquer tipo para as mensagens de acordo com a necessidade, garantindo a flexibilidade.

![Rest Cli](https://i.imgur.com/fnzb5Na.jpg)

* A utilização dessa arquitetura permite a construção de Web Services manuteníveis e escaláveis, que são características de grande importância devido ao fato do Ecom_merci se tratar de um framework de Infra estrutura.

<br>


<br>

## Referências

<br>

