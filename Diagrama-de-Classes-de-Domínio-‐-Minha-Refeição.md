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

## 3. Classes e enumerações identificadas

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
| **StatusAssinatura** | Enumeração que representa os possíveis estados de uma assinatura: PENDENTE, ATIVA e CANCELADA. |
| **StatusPedido** | Enumeração que representa os possíveis estados de um pedido: EM_MONTAGEM, APROVADO e CANCELADO. |
| **StatusPagamento** | Enumeração que representa os possíveis estados de um pagamento: PENDENTE, AUTORIZADO e RECUSADO. |

## 4. Diagrama de classes do domínio

O diagrama apresenta as classes identificadas, seus atributos, enumerações e relacionamentos, incluindo as multiplicidades definidas nas duas extremidades das associações.

As associações simples são representadas por linhas contínuas, sem setas de navegabilidade. Para indicar apenas o sentido de leitura do nome de cada associação, foi adotada uma convenção textual junto ao verbo da relação: `(>)` indica leitura da esquerda para a direita, `(<)` indica leitura da direita para a esquerda e `(v)` indica leitura de cima para baixo.

Esses símbolos não representam navegabilidade entre as classes. Sua função é somente indicar como o nome da associação deve ser lido. Por exemplo, `contrata(v)` deve ser interpretado como **Assinante contrata Assinatura**, enquanto `recebe(<)` indica que a associação deve ser lida no sentido de **Assinante recebe CodigoConfirmacao**.

No modelo também são utilizadas agregação, composição e generalização de acordo com a relação existente entre as classes.
 
<img width="2737" height="1710" alt="image" src="https://github.com/user-attachments/assets/ab72bde7-0515-4e81-815a-661ef20217f7" />
[Clique aqui para abrir o diagrama em tamanho maior](
<img width="2737" height="1710" alt="image" src="https://github.com/user-attachments/assets/7c32d03e-da90-4dcd-8f28-9a6add05c99d" />
)

## 5. Principais associações

As principais associações identificadas foram:

- Assinante **recebe** CodigoConfirmacao;
- Assinante **contrata** Assinatura;
- Assinante **registra** PreferenciaAlimentar;
- Assinante **cadastra** CartaoCredito;
- Assinante **possui** EnderecoEntrega;
- Assinatura **utiliza** PlanoAssinatura;
- Assinatura **gera** Pedido;
- Assinatura **registra** Pagamento;
- Pedido **gera** Entrega;
- Entrega **ocorre em** EnderecoEntrega;
- Pagamento **utiliza** CartaoCredito;
- Pagamento **solicita autorização a** OperadoraCartao;
- PreferenciaAlimentar **filtra** PratoPrincipal;
- Cardapio **disponibiliza** ItemCardapio;
- Pedido **contém** ItemPrato;
- Pedido **contém** ItemAcompanhamento;
- Pedido **contém** ItemSobremesa;
- ItemPrato **referencia** PratoPrincipal;
- ItemAcompanhamento **referencia** Acompanhamento;
- ItemSobremesa **referencia** Sobremesa.

PratoPrincipal, Acompanhamento e Sobremesa são especializações de ItemCardapio.

## 6. Multiplicidades

As multiplicidades indicam quantas instâncias de uma classe podem estar relacionadas a uma instância da classe localizada na outra extremidade da associação.

Foram utilizadas as seguintes representações:

- `1`: exatamente um;
- `0..1`: zero ou um;
- `0..*`: zero ou vários;
- `1..*`: um ou vários.

No modelo, um Assinante pode contratar zero ou várias Assinaturas, enquanto cada Assinatura está associada a exatamente um Assinante.

Cada Assinatura utiliza exatamente um PlanoAssinatura, enquanto um mesmo PlanoAssinatura pode estar relacionado a várias Assinaturas.

Uma Assinatura pode gerar vários Pedidos ao longo de sua existência, enquanto cada Pedido está associado a exatamente uma Assinatura.

Um Pedido pode possuir zero ou uma Entrega (`0..1`), pois a entrega pode ainda não ter sido gerada. Cada Entrega existente está vinculada a exatamente um Pedido.

Cada Entrega ocorre em exatamente um EnderecoEntrega, enquanto um mesmo endereço pode ser utilizado em várias entregas.

Um Pedido contém um ou vários ItemPrato e pode conter zero ou vários ItemAcompanhamento e ItemSobremesa. Cada um desses itens pertence a exatamente um Pedido.

Cada ItemPrato referencia exatamente um PratoPrincipal, cada ItemAcompanhamento referencia exatamente um Acompanhamento e cada ItemSobremesa referencia exatamente uma Sobremesa. Uma mesma opção do cardápio pode ser referenciada por vários itens de pedidos diferentes.

Um Cardapio disponibiliza um ou vários ItemCardapio, enquanto um mesmo item pode aparecer em diferentes cardápios.

A relação entre PreferenciaAlimentar e PratoPrincipal possui multiplicidade `0..*` nas duas extremidades, permitindo que uma preferência esteja relacionada a vários pratos e que um prato esteja relacionado a diferentes preferências.

## 7. Tipos de relacionamento

O modelo utiliza associação simples, agregação, composição e generalização.

- **Associação simples:** é representada por uma linha contínua entre as classes, sem seta de navegabilidade. Foi utilizada nos relacionamentos em que existe uma relação entre as classes, mas não há dependência de ciclo de vida entre elas. Exemplos incluem Assinante e Assinatura, Assinatura e PlanoAssinatura, Pedido e Entrega, Entrega e EnderecoEntrega, Pagamento e CartaoCredito e Pagamento e OperadoraCartao.

- **Sentido de leitura das associações:** para indicar como o nome de cada associação deve ser interpretado sem utilizar setas de navegabilidade, foram adotados os símbolos `(>)`, `(<)` e `(v)` junto ao verbo da associação. `(>)` indica leitura da esquerda para a direita, `(<)` indica leitura da direita para a esquerda e `(v)` indica leitura de cima para baixo. Esses símbolos funcionam apenas como indicação textual do sentido de leitura e não fazem parte das extremidades das associações.

- **Agregação:** é representada por um losango vazio junto à classe que representa o todo. Foi utilizada entre Cardapio e ItemCardapio. O Cardapio reúne e disponibiliza itens, porém um ItemCardapio não depende da existência de um cardápio específico e pode ser disponibilizado em outros períodos.

- **Composição:** é representada por um losango preenchido junto à classe que representa o todo. Foi utilizada entre Pedido e ItemPrato, ItemAcompanhamento e ItemSobremesa. Esses itens representam escolhas específicas realizadas dentro de um pedido e dependem desse pedido no contexto do domínio.

- **Generalização:** é representada por um triângulo vazio apontando para a classe mais geral. PratoPrincipal, Acompanhamento e Sobremesa são especializações de ItemCardapio.

- **Classes de itens do pedido:** ItemPrato, ItemAcompanhamento e ItemSobremesa representam as escolhas realizadas em um Pedido e permitem armazenar informações específicas de cada seleção, como a quantidade. Essas classes estão relacionadas aos respectivos itens do cardápio: PratoPrincipal, Acompanhamento e Sobremesa.

O relacionamento entre Pedido e Entrega é representado por uma associação simples, pois nem todo pedido possui uma entrega e não foi estabelecida uma dependência de ciclo de vida entre esses objetos.

Da mesma forma, os relacionamentos de Assinante com CodigoConfirmacao, PreferenciaAlimentar, CartaoCredito e EnderecoEntrega são representados por associações simples, evitando o uso de agregação ou composição quando não existe uma relação clara de pertencimento ou dependência de existência.