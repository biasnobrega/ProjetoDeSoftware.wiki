# Protótipo - Minha Refeição

## Identificação do grupo

**Curso:** Ciência da Computação  
**Disciplina:** Projeto de Software  
**Professora:** Ana Claudia Rossi  
**Projeto:** Minha Refeição  

| Integrante | RA |
|---|---|
| [Beatriz Silva Nóbrega] | [10435789] |
| [Eduardo Kenji Hernandes Ikematu] | [10439924] |

## 1. Acesso ao protótipo

**Link do protótipo:** [https://www.figma.com/make/hnIdoltg60P1GVM5dfVtzD/Criar-tela-de-conta?fullscreen=1&t=2xNQxom6Gp6rrGO2-1&code-node-id=0-6]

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
2. Confirmação por SMS;
3. Escolha e confirmação do plano;
4. Preferências alimentares;
5. Pratos, acompanhamentos e sobremesas;
6. Resumo do pedido;
7. Endereço de entrega;
8. Pagamento;
9. Assinatura confirmada.

![Sequência de telas do protótipo](INSERIR-AQUI-O-LINK-DA-IMAGEM)

## 6. Vídeo explicativo

O vídeo apresenta a navegação completa pelo caminho feliz do protótipo. Cada integrante explica as telas e funcionalidades relacionadas à parte pela qual ficou responsável.

**Link do vídeo:** [INSERIR AQUI O LINK DO VÍDEO]

