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

O cenário descreve a contratação de um plano na plataforma Minha Refeição. O assinante valida seu número de celular, escolhe um plano, registra suas preferências alimentares e seleciona pratos principais, acompanhamentos e sobremesas.

Depois de conferir o pedido, informa o endereço de entrega e realiza o pagamento com cartão de crédito. Após a autorização da operadora, a assinatura é ativada, o pedido é aprovado e um protocolo é gerado.

## 2. Construção do modelo de domínio

Inicialmente, foram identificados os substantivos presentes no cenário como candidatos a classes. Depois, os candidatos foram analisados para eliminar termos redundantes, vagos ou que representavam apenas atributos.

| Candidatos identificados | Decisão |
|---|---|
| Usuário, cliente e assinante | Unificados na classe **Assinante** |
| Plano e plano de assinatura | Unificados na classe **PlanoAssinatura** |
| Número de celular | Definido como atributo de Assinante |
| Quantidade, periodicidade e valor | Definidos como atributos de PlanoAssinatura |
| Status, protocolo e datas | Definidos como atributos das classes correspondentes |
| SMS | Considerado apenas o meio de envio do CodigoConfirmacao |
| Sistema e plataforma | Eliminados por não serem entidades do domínio |
| Itens selecionados | Representados por ItemPrato, ItemAcompanhamento e ItemSobremesa |

## 3. Classes identificadas

| Classe | Descrição |
|---|---|
| **Assinante** | Usuário responsável pela contratação do plano. |
| **CodigoConfirmacao** | Código utilizado para validar o celular do assinante. |
| **PlanoAssinatura** | Define quantidade de refeições, periodicidade e valor. |
| **Assinatura** | Representa a contratação de um plano pelo assinante. |
| **PreferenciaAlimentar** | Registra as preferências alimentares do assinante. |
| **EnderecoEntrega** | Armazena o endereço utilizado nas entregas. |
| **Cardapio** | Reúne as opções de alimentação disponíveis. |
| **PratoPrincipal** | Representa um prato principal do cardápio. |
| **Acompanhamento** | Representa um acompanhamento do cardápio. |
| **Sobremesa** | Representa uma sobremesa do cardápio. |
| **Pedido** | Reúne a composição escolhida pelo assinante. |
| **ItemPrato** | Registra um prato e sua quantidade no pedido. |
| **ItemAcompanhamento** | Registra um acompanhamento e sua quantidade. |
| **ItemSobremesa** | Registra uma sobremesa e sua quantidade. |
| **Pagamento** | Registra o pagamento da assinatura. |
| **CartaoCredito** | Representa o cartão utilizado no pagamento. |
| **OperadoraCartao** | Representa a operadora responsável pela autorização. |

## 4. Diagrama de classes do domínio

O diagrama apresenta as classes identificadas, seus atributos e seus relacionamentos.

As associações possuem nomes, sentidos de leitura e multiplicidades nas duas extremidades.


<img width="1600" height="1447" alt="image" src="https://github.com/user-attachments/assets/2a385d52-68e8-4d48-bc24-a3a2a8b25cd9" />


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
- Cardapio **disponibiliza** pratos, acompanhamentos e sobremesas;
- Pedido **contém** os itens selecionados;
- Pagamento **utiliza** CartaoCredito;
- Pagamento **solicita autorização à** OperadoraCartao.

## 6. Multiplicidades

As multiplicidades indicam quantos objetos de uma classe podem estar relacionados aos objetos de outra classe.

Foram utilizadas as seguintes representações:

- `1`: exatamente um;
- `0..1`: zero ou um;
- `0..*`: zero ou vários;
- `1..*`: um ou vários.

Por exemplo, um assinante pode possuir várias assinaturas, mas cada assinatura pertence a apenas um assinante. Cada assinatura utiliza um plano, enquanto o mesmo plano pode ser utilizado por várias assinaturas.

## 7. Tipos de relacionamento

O modelo utiliza os seguintes relacionamentos UML:

- **Associação simples:** utilizada quando as classes se relacionam, mas podem existir independentemente. Exemplo: Assinatura e PlanoAssinatura.
- **Agregação:** utilizada entre Cardapio e as opções de alimentação, pois os pratos podem existir independentemente de um cardápio específico.
- **Composição:** utilizada entre Pedido e seus itens, pois ItemPrato, ItemAcompanhamento e ItemSobremesa só existem dentro de um pedido.
- **Classes associativas:** ItemPrato, ItemAcompanhamento e ItemSobremesa armazenam as quantidades das opções selecionadas.

