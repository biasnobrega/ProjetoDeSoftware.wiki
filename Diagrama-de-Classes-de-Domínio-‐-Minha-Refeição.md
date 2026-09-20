# Modelo de Domínio - Minha Refeição

## Identificação do grupo

**Curso:** Ciência da Computação  
**Disciplina:** Projeto de Software  
**Professora:** Ana Claudia Rossi  
**Projeto:** Minha Refeição  

| Integrante | RA |
|---|---|
| Beatriz Silva Nóbrega | 10435789 |
| Eduardo Kenji Hernandes Ikematu | 10439924 |

## 1. Cenário de caso de uso

**Caso de uso:** Assinar Plano de Refeições  
**Ator principal:** Assinante  
**Ator secundário:** Operadora de Cartão de Crédito  

O cenário descreve a contratação de um plano na plataforma Minha Refeição. O assinante valida seu número de celular, escolhe um plano e registra suas preferências alimentares. A partir dessas preferências, o sistema apresenta os pratos compatíveis para que o assinante selecione os pratos principais, os acompanhamentos e as sobremesas.

Depois de conferir o pedido, o assinante informa o endereço e realiza o pagamento com cartão de crédito. Após a autorização da operadora, a assinatura é ativada e o pedido é aprovado. O pedido pode então gerar uma entrega vinculada ao endereço informado.

## 2. Construção do modelo de domínio

Inicialmente, foram identificados os substantivos presentes no cenário como candidatos a classes. Depois, os candidatos foram analisados para eliminar termos redundantes, vagos ou que representavam apenas atributos.

| Candidatos identificados | Decisão |
|---|---|
| Usuário, cliente e assinante | Unificados na classe **Assinante** |
| Plano e plano de assinatura | Unificados na classe **PlanoAssinatura** |
| Número de celular | Definido como atributo de Assinante |
| Quantidade, periodicidade e valor | Definidos como atributos de PlanoAssinatura |
| SMS | Considerado apenas o meio de envio do CodigoConfirmacao |
| Sistema e plataforma | Eliminados por não serem entidades do domínio |
| Cardápio e opções disponíveis | Representados por **Cardapio**, **ItemCardapio** e suas especializações |
| Itens selecionados no pedido | Representados por ItemPrato, ItemAcompanhamento e ItemSobremesa |
| Entrega, previsão e situação da entrega | Representadas pela classe **Entrega** e por seus atributos |
| Preferência e escolha dos pratos | A PreferenciaAlimentar filtra os pratos antes da seleção |

## 3. Classes identificadas

| Classe | Descrição |
|---|---|
| **Assinante** | Usuário responsável pela contratação do plano. |
| **CodigoConfirmacao** | Código utilizado para validar o celular do assinante. |
| **PlanoAssinatura** | Define quantidade de refeições, periodicidade e valor. |
| **Assinatura** | Representa a contratação de um plano pelo assinante. |
| **PreferenciaAlimentar** | Registra as preferências ou restrições alimentares do assinante. |
| **EnderecoEntrega** | Armazena um endereço cadastrado pelo assinante. |
| **Cardapio** | Reúne as opções disponíveis em determinado período. |
| **ItemCardapio** | Representa uma opção disponibilizada no cardápio e reúne seus dados comuns. |
| **PratoPrincipal** | Especialização de ItemCardapio que representa um prato principal. |
| **Acompanhamento** | Especialização de ItemCardapio que representa um acompanhamento. |
| **Sobremesa** | Especialização de ItemCardapio que representa uma sobremesa. |
| **Pedido** | Reúne a composição escolhida pelo assinante. |
| **Entrega** | Representa a entrega gerada por um pedido e realizada em um endereço. |
| **ItemPrato** | Registra um prato e sua quantidade no pedido. |
| **ItemAcompanhamento** | Registra um acompanhamento e sua quantidade no pedido. |
| **ItemSobremesa** | Registra uma sobremesa e sua quantidade no pedido. |
| **Pagamento** | Registra o pagamento ou a tentativa de pagamento da assinatura. |
| **CartaoCredito** | Representa o cartão utilizado no pagamento. |
| **OperadoraCartao** | Representa a operadora responsável pela autorização. |

## 4. Diagrama de classes do domínio

O diagrama apresenta as classes identificadas, seus atributos e seus relacionamentos.

As associações direcionais utilizam pontas de seta abertas e sem preenchimento. As relações também possuem nomes, sentidos de leitura e multiplicidades nas duas extremidades.


<img width="1600" height="1423" alt="image" src="https://github.com/user-attachments/assets/d0238573-cc0e-42ee-824c-1f98d0744943" />


## 5. Principais associações

As principais associações identificadas foram:

- Assinante **contrata** Assinatura;
- Assinante **recebe** CodigoConfirmacao;
- Assinante **possui** EnderecoEntrega;
- Assinante **registra** PreferenciaAlimentar;
- Assinante **cadastra** CartaoCredito;
- Assinatura **utiliza** PlanoAssinatura;
- Assinatura **gera** Pedido;
- Assinatura **registra** Pagamento;
- Cardapio **disponibiliza** ItemCardapio;
- PratoPrincipal, Acompanhamento e Sobremesa são especializações de ItemCardapio;
- PreferenciaAlimentar **filtra** PratoPrincipal antes da escolha;
- Pedido **contém** os itens selecionados;
- Pedido **gera** Entrega;
- Entrega **ocorre em** EnderecoEntrega;
- Pagamento **utiliza** CartaoCredito;
- Pagamento **solicita autorização à** OperadoraCartao.

## 6. Multiplicidades

As multiplicidades indicam quantos objetos de uma classe podem estar relacionados aos objetos de outra classe.

Foram utilizadas as seguintes representações:

- `1`: exatamente um;
- `0..1`: zero ou um;
- `0..*`: zero ou vários;
- `1..*`: um ou vários.

Por exemplo, um assinante pode possuir várias assinaturas, mas cada assinatura pertence a apenas um assinante. Um cardápio disponibiliza um ou vários itens. Um pedido pode ainda não possuir uma entrega, porém cada entrega existente pertence obrigatoriamente a um único pedido. Uma preferência alimentar pode filtrar vários pratos, e um prato pode estar relacionado a várias preferências.

## 7. Tipos de relacionamento

O modelo utiliza os seguintes relacionamentos UML:

- **Associação direcionada:** representada por uma linha contínua com uma ponta de seta aberta e sem preenchimento. Indica o sentido de leitura da relação, como em Assinatura **gera** Pedido e PreferenciaAlimentar **filtra** PratoPrincipal.
- **Agregação:** representada por um losango vazio junto à classe que reúne os objetos. Foi utilizada entre Cardapio e ItemCardapio e entre Assinante e CartaoCredito, pois esses objetos podem existir de forma independente.
- **Composição:** representada por um losango preenchido junto à classe que representa o todo. Foi utilizada entre Assinante e CodigoConfirmacao, entre Assinante e EnderecoEntrega, entre Pedido e seus itens e entre Pedido e Entrega. Nesses casos, os objetos representados como partes dependem do objeto principal dentro do sistema.
- **Generalização:** representada por um triângulo vazio apontando para a classe mais geral. Indica que PratoPrincipal, Acompanhamento e Sobremesa são tipos de ItemCardapio.
- **Classes associativas:** ItemPrato, ItemAcompanhamento e ItemSobremesa armazenam as quantidades das opções selecionadas no pedido.

Os losangos preenchidos utilizados nas composições não são pontas de seta. O preenchimento é parte da notação UML e indica dependência de existência. As pontas das setas usadas nas associações direcionadas devem permanecer abertas e sem preenchimento.