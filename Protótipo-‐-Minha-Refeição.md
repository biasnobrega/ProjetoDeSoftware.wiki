
## Identificação do grupo

**Curso:** Ciência da Computação  
**Disciplina:** Projeto de Software  
**Professora:** Ana Claudia Rossi  
**Projeto:** Minha Refeição  

| Integrante | RA |
|---|---|
| Beatriz Silva Nóbrega | 10435789 |
| Eduardo Kenji Hernandes Ikematu | 10439924 |

## 1. Acesso ao protótipo

**Link do protótipo:** https://www.figma.com/make/hnIdoltg60P1GVM5dfVtzD/Criar-tela-de-conta?fullscreen=1&t=2xNQxom6Gp6rrGO2-1&code-node-id=0-6

## 2. Cenário de caso de uso

**Caso de uso:** Assinar Plano de Refeições
**Ator principal:** Assinante
**Ator secundário:** Operadora de Cartão de Crédito

O assinante informa seu número de celular e confirma o código recebido por SMS. Depois da validação, escolhe um plano, informa suas preferências alimentares e seleciona os pratos principais, os acompanhamentos e as sobremesas.

Após conferir a composição do pedido, o assinante informa o endereço de entrega e os dados do cartão de crédito. Com a autorização do pagamento, o sistema ativa a assinatura, aprova o pedido, gera um protocolo e apresenta a confirmação da contratação.

## 3. Fluxo principal - Caminho feliz

Para demonstrar o caminho feliz, foi utilizado o **Plano Equilíbrio**, que permite a seleção de 20 refeições.

A sequência de navegação apresentada no protótipo e no vídeo foi:

1. Acessar a tela inicial e clicar em **“Começar”**.
2. Selecionar a opção **“Criar uma conta”**.
3. Informar o número de celular.
4. Clicar em **“Continuar”**.
5. Informar e confirmar o código de validação recebido por SMS.
6. Escolher o **Plano Equilíbrio**.
7. Clicar em **“Continuar”**.
8. Conferir e confirmar o plano selecionado.
9. Selecionar a preferência alimentar **“Não tenho restrições”**.
10. Selecionar 10 unidades de **“Frango grelhado”**.
11. Selecionar 10 unidades de **“Omelete de legumes”**, totalizando as 20 refeições permitidas pelo plano.
12. Selecionar três opções de acompanhamentos.
13. Selecionar 10 unidades de **“Mousse de chocolate”**.
14. Selecionar 10 unidades de **“Frutas frescas”**, totalizando 20 sobremesas.
15. Conferir e confirmar a composição do pedido.
16. Clicar em **“Continuar”**.
17. Informar o CEP.
18. Preencher rua, número, complemento ou apartamento, bairro e cidade.
19. Conferir e confirmar o endereço de entrega.
20. Informar o nome do titular, número do cartão, validade e CVV.
21. Clicar em **“Confirmar pagamento”**.
22. Aguardar o processamento do pagamento.
23. Visualizar a confirmação da assinatura, incluindo plano contratado, refeições, periodicidade, endereço, primeira entrega e protocolo.

## 4. Diagrama da navegação

```mermaid
flowchart TD
    A[Tela inicial] --> B[Criação da conta]
    B --> C[Validação por SMS]
    C --> D[Escolha do Plano Equilíbrio]
    D --> E[Preferências alimentares]
    E --> F[Seleção de 20 refeições]
    F --> G[Seleção de acompanhamentos]
    G --> H[Seleção de 20 sobremesas]
    H --> I[Resumo do pedido]
    I --> J[Endereço de entrega]
    J --> K[Pagamento com cartão]
    K --> L[Processamento do pagamento]
    L --> M[Assinatura confirmada]
```

## 5. Telas do protótipo

Abaixo está a sequência das principais telas desenvolvidas para representar o caminho feliz.

> Inserir nesta seção uma imagem geral das telas ou algumas capturas das principais etapas do protótipo.

**Sugestão de imagens:**

1. Tela inicial e criação da conta;
<img width="526" height="886" alt="image" src="https://github.com/user-attachments/assets/2ddfa464-01f1-4c1d-8370-1e45fdcbdf16" />

2. Confirmação por SMS;
<img width="525" height="889" alt="image" src="https://github.com/user-attachments/assets/2f1947e0-b2e5-4dd8-a8d5-5419dd87c758" />

3. Escolha e confirmação do plano;
<img width="525" height="891" alt="image" src="https://github.com/user-attachments/assets/4d244110-2bfd-4a78-b7d5-deffc03b6d22" />

4. Preferências alimentares;
<img width="503" height="892" alt="image" src="https://github.com/user-attachments/assets/5df8208d-6870-4227-8897-6ff270123f74" />

5. Pratos, acompanhamentos e sobremesas;
<img width="549" height="893" alt="image" src="https://github.com/user-attachments/assets/2ea966bd-9e01-47ed-aa9f-27effe1ba6cb" />
<img width="515" height="889" alt="image" src="https://github.com/user-attachments/assets/5ba22dae-187a-45a9-9e4e-27b6121b59bf" />
<img width="478" height="888" alt="image" src="https://github.com/user-attachments/assets/97ed9ac4-5745-4017-a952-68547c2ff92e" />

6. Resumo do pedido;
<img width="477" height="900" alt="image" src="https://github.com/user-attachments/assets/adcb5067-6c7b-464a-99d4-d30e5962a953" />

7. Endereço de entrega;
<img width="484" height="882" alt="image" src="https://github.com/user-attachments/assets/f9164d33-58f8-43f3-89f8-b1cd2f92283b" />

8. Pagamento;
<img width="452" height="889" alt="image" src="https://github.com/user-attachments/assets/b6a3b9ae-7a58-4875-a473-1487906b29fa" />

9. Assinatura confirmada.
<img width="446" height="882" alt="image" src="https://github.com/user-attachments/assets/fa298c8b-1adb-41fa-bd20-d5ff52c8b8b6" />

## 6. Vídeo explicativo

O vídeo apresenta a navegação completa pelo caminho feliz do protótipo. Cada integrante explica as telas e funcionalidades relacionadas à parte pela qual ficou responsável.

**Link do vídeo:** https://youtu.be/cakEoc--b2U

## 7. Lista de classes candidatas identificadas

A partir da leitura do cenário de caso de uso “Assinar Plano de Refeições” e das informações apresentadas no protótipo, foram identificados os seguintes conceitos como candidatos a classes do sistema:

| Classe candidata | O que representa no cenário |
|---|---|
| **Assinante** | Pessoa que contrata o plano e seleciona as refeições. Também aparece no enunciado como usuário ou cliente. |
| **CodigoConfirmacao** | Código enviado por SMS para validar o número de celular do assinante. |
| **PlanoAssinatura** | Opção oferecida com quantidade de refeições, periodicidade de entrega e valor. |
| **Assinatura** | Contratação de um plano pelo assinante, com situação como Aguardando Pagamento ou Ativa. |
| **PreferenciaAlimentar** | Preferência ou restrição informada pelo assinante e considerada na apresentação dos pratos. |
| **Cardapio** | Conjunto de opções de alimentação disponíveis para escolha. |
| **Refeicao / Marmita** | Refeição que o assinante deseja receber conforme o plano contratado. |
| **PratoPrincipal** | Prato escolhido entre as opções disponíveis no cardápio. |
| **Acompanhamento** | Alimento selecionado para acompanhar o prato principal. |
| **Sobremesa** | Opção de sobremesa selecionada para compor o pedido. |
| **Pedido** | Conjunto de pratos, acompanhamentos e sobremesas escolhidos pelo assinante. |
| **EnderecoEntrega** | Local informado pelo assinante para receber o pedido. |
| **Entrega** | Entrega do pedido no endereço informado, com uma data prevista. |
| **Pagamento** | Pagamento da assinatura, cuja autorização é solicitada à operadora. |
| **CartaoCredito** | Meio de pagamento informado pelo assinante. |
| **OperadoraCartao** | Entidade externa responsável por autorizar ou recusar o pagamento. |

Esta lista corresponde ao levantamento inicial de candidatos, não ao modelo de classes definitivo. No refinamento, os conceitos podem ser agrupados ou desdobrados em outras classes. Por exemplo, Refeicao/Marmita pode ser representada pela composição do Pedido.

Informações como número de celular, quantidade, periodicidade, valor, status e protocolo foram identificadas como atributos dos conceitos correspondentes, e não como classes separadas. O SMS foi considerado o meio de envio do código de confirmação.