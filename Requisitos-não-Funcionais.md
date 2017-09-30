# Tipos de requisitos não funcionais

![Tipos de requisitos não funcionais](http://i.imgur.com/Mo5g7k1.png)

# Requisitos de produtos

### Requisitos de usabilidade
|**Requisito**|**Requisitos de usabilidade**|
|---|---|
|RNF01| O sistema deverá ser operável por usuários sem a necessidade de treinamento prévio.|
|RNF02| O sistema deverá fazer uso de design responsivo na implementação de suas interfaces gráficas, sendo assim, deverá se comportar adequadamente em navegadores acessados via computador, smartphone e tablet.|
|RNF03| O sistema deverá ser disponibilizado em português.|

### Requisitos de confiabilidade
|**Requisito**|**Requisitos de confiabilidade**|
|---|---|
|RNF04| Apenas usuários administradores devem possuir acesso à camada de administração do sistema.
|RNF05| A senha do usuário será gravada/trafegada utilizando-se o algoritmo  PBKDF2 com uma hash SHA256.|
|RNF06| As únicas informações que o sistema poderá exibir à respeito de cartões de crédito salvos previamente na conta do usuário são os últimos 4 dígitos, a data de validade e a operadora.|

### Requisitos de portabilidade
|**Requisito**|**Requisitos de portabilidade**|
|---|---|
|RNF07| O sistema deverá funcionar nos navegadores Google Chrome, Mozilla Firefox e Safari.|


# Requisitos organizacionais

### Requisitos de entrega
|**Requisito**|**Requisitos de Implementação**|
|---|---|
|RNF08|O desenvolvimento do sistema deverá ser feito de maneira incremental com os PI’s seguindo a fundamentação do SAFe.   |
|RNF09|Os entregáveis relacionados à arquitetura do sistema e ao nível gerencial de equipe deverão ser elaborados de acordo com as datas estimadas no Kanban do projeto.|
|RNF10|A priorização das features para cada entrega de incremento do produto deverá ser feita com a estimativa e critérios de aceitação recomendados pelo SAFe.|

### Requisitos de implementação
|**Requisito**|**Requisitos de implementação**|
|---|---|
|RNF11| O sistema será desenvolvido utilizando a linguagem Python sob o framework Django.|
|RNF12| Todas as variáveis de entrada terão “vazio”, ou equivalentes, como valor default.|

### Requisitos padrões
|**Requisito**|**Requisitos padrões**|
|---|---|
|RNF13|O sistema será desenvolvido utilizando o paradigma de programação orientado a objetos.|


# Requisitos externos

### Requisitos éticos
|**Requisito**|**Requisitos éticos**|
|---|---|
|RNF14|O sistema deverá se comunicar com o banco de dados SQLite 3.|
|RNF15|O sistema não apresentará aos usuários quaisquer dados de caráter privativo, tais como informações pessoais de outros usuários.|

### Requisitos legais
|**Requisito**|**Requisitos legais**|
|---|---|
|RNF16|O sistema deverá atender às normas legais no que se refere à comercialização online de produtos.|


### SIG (Softgoal Interdependency Graph)
![SIG](https://i.imgur.com/NCmcJM2.png)

