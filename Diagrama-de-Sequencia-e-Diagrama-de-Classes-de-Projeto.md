## Identificação do grupo

**Curso:** Ciência da Computação  
**Disciplina:** Projeto de Software  
**Professora:** Ana Claudia Rossi  
**Projeto:** Minha Refeição  

| Integrante | RA |
|---|---|
| Beatriz Silva Nóbrega | 10435789 |
| Eduardo Kenji Hernandes Ikematu | 10439924 |

## Sumário

1. [Cenário de caso de uso](#1-cenário-de-caso-de-uso)
2. [Protótipo de referência](#2-protótipo-de-referência)
3. [Objetos participantes e distribuição de responsabilidades](#3-objetos-participantes-e-distribuição-de-responsabilidades)
4. [Estímulos do ator](#4-estímulos-do-ator)
5. [Diagramas de sequência](#5-diagramas-de-sequência)
6. [Diagrama de classes de projeto](#6-diagrama-de-classes-de-projeto)
7. [Classes de projeto novas](#7-classes-de-projeto-novas)
8. [Mapeamento das mensagens para os métodos das classes](#8-mapeamento-das-mensagens-para-os-métodos-das-classes)
9. [Relacionamentos derivados dos diagramas de sequência](#9-relacionamentos-derivados-dos-diagramas-de-sequência)
10. [Refinamentos em relação ao modelo de domínio](#10-refinamentos-em-relação-ao-modelo-de-domínio)
11. [Revisão após a autoavaliação](#11-revisão-após-a-autoavaliação)

---

## 1. Cenário de caso de uso

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

**Pré-condição:** planos de assinatura disponíveis e cardápio atualizado.  
**Pós-condição:** dados do assinante validados e armazenados, plano selecionado, preferências registradas, refeições selecionadas, endereço de entrega armazenado e pagamento confirmado.

Os diagramas a seguir realizam o fluxo principal (passos 1 a 32) e os fluxos alternativos FA1 (código de confirmação inválido), FA2 (quantidade de refeições incompatível com o plano) e FA3 (pagamento não autorizado). Para facilitar a leitura, o cenário foi dividido em seis diagramas de sequência, na mesma ordem das telas do protótipo:

| Diagrama | Passos do cenário | Telas do protótipo | Fluxo alternativo |
|---|---|---|---|
| DS1 – Validar celular | 1 a 4 | Criação da conta, Validação por SMS | FA1 |
| DS2 – Escolher plano e preferências | 5 a 9 | Escolha do Plano Equilíbrio, Preferências alimentares | – |
| DS3 – Selecionar pratos principais | 10 a 12 | Seleção de 20 refeições | FA2 |
| DS4 – Selecionar acompanhamentos e sobremesas | 13 a 18 | Seleção de acompanhamentos, Seleção de 20 sobremesas | FA2 |
| DS5 – Conferir pedido e informar endereço | 19 a 24 | Resumo do pedido, Endereço de entrega | – |
| DS6 – Pagar e confirmar assinatura | 25 a 32 | Pagamento com cartão, Processamento, Assinatura confirmada | FA3 |

## 2. Protótipo de referência

Os diagramas de sequência seguem a navegação do protótipo da Entrega 1 (caminho feliz com o **Plano Equilíbrio**, 20 refeições e 20 sobremesas).

**Protótipo navegável:** https://www.figma.com/make/hnIdoltg60P1GVM5dfVtzD/Criar-tela-de-conta?fullscreen=1&t=2xNQxom6Gp6rrGO2-1&code-node-id=0-6  
**Página da Entrega 1 na Wiki:** [Protótipo ‐ Minha Refeição](Protótipo-‐-Minha-Refeição)

| Diagrama | Telas do protótipo |
|---|---|
| DS1 | <img width="160" alt="Criação da conta" src="https://github.com/user-attachments/assets/2ddfa464-01f1-4c1d-8370-1e45fdcbdf16" /> <img width="160" alt="Validação por SMS" src="https://github.com/user-attachments/assets/2f1947e0-b2e5-4dd8-a8d5-5419dd87c758" /> |
| DS2 | <img width="160" alt="Escolha do plano" src="https://github.com/user-attachments/assets/4d244110-2bfd-4a78-b7d5-deffc03b6d22" /> <img width="160" alt="Preferências alimentares" src="https://github.com/user-attachments/assets/5df8208d-6870-4227-8897-6ff270123f74" /> |
| DS3 | <img width="160" alt="Seleção de pratos" src="https://github.com/user-attachments/assets/2ea966bd-9e01-47ed-aa9f-27effe1ba6cb" /> |
| DS4 | <img width="160" alt="Seleção de acompanhamentos" src="https://github.com/user-attachments/assets/5ba22dae-187a-45a9-9e4e-27b6121b59bf" /> <img width="160" alt="Seleção de sobremesas" src="https://github.com/user-attachments/assets/97ed9ac4-5745-4017-a952-68547c2ff92e" /> |
| DS5 | <img width="160" alt="Resumo do pedido" src="https://github.com/user-attachments/assets/adcb5067-6c7b-464a-99d4-d30e5962a953" /> <img width="160" alt="Endereço de entrega" src="https://github.com/user-attachments/assets/f9164d33-58f8-43f3-89f8-b1cd2f92283b" /> |
| DS6 | <img width="160" alt="Pagamento" src="https://github.com/user-attachments/assets/b6a3b9ae-7a58-4875-a473-1487906b29fa" /> <img width="160" alt="Assinatura confirmada" src="https://github.com/user-attachments/assets/fa298c8b-1adb-41fa-bd20-d5ff52c8b8b6" /> |

## 3. Objetos participantes e distribuição de responsabilidades

Seguindo o roteiro de Bezerra (2015) visto no Tópico 7, foi colocado um objeto de **fronteira** para cada ator (e para o serviço externo de SMS), um **controlador** para o caso de uso e os objetos **entidade** do modelo de domínio. Cada estímulo do ator entra pela fronteira, o controlador o repassa e a mensagem chega à entidade que tem a informação (atributo) ou conhece o objeto (ligação) capaz de respondê-la. Nos diagramas, cada grupo aparece em uma área (box) própria.

| Estereótipo | Objeto | Responsabilidade |
|---|---|---|
| «boundary» | `:TelaAssinatura` | Telas do protótipo. Recebe os estímulos do Assinante e exibe as respostas. Não contém regras de negócio. |
| «boundary» | `:InterfaceSMS` | Comunicação com o serviço de envio de SMS. |
| «boundary» | `:InterfaceOperadoraCartao` | Comunicação com o ator Operadora de Cartão de Crédito. |
| «control» | `:ControladorAssinatura` | Coordena o caso de uso e repassa cada estímulo para a entidade que tem a informação. |
| «collection» | `:Assinantes` | Coleção dos assinantes cadastrados (busca por celular). |
| «collection» | `:PlanosAssinatura` | Coleção dos planos de assinatura disponíveis. |
| «entity» | `:Cardapio` | Contém os itens do cardápio, filtra e busca pratos, acompanhamentos e sobremesas. |
| «entity» | `Assinante`, `CodigoConfirmacao`, `PreferenciaAlimentar`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `ItemPedido` (`ItemPrato`, `ItemAcompanhamento`, `ItemSobremesa`), `PratoPrincipal`, `Acompanhamento`, `Sobremesa`, `EnderecoEntrega`, `Entrega`, `CartaoCredito`, `Pagamento` | Classes do modelo de domínio (Entrega 2), agora com métodos. |

## 4. Estímulos do ator

Estímulos que o **Assinante** gera na `:TelaAssinatura` e que o sistema deve responder:

| # | Estímulo | Passo | Resposta do sistema |
|---|---|---|---|
| 1 | `informarCelular(celular)` | 1 | Gera o código e envia por SMS (passo 2) |
| 2 | `informarCodigo(codigo)` | 3 | Valida o código (passo 4) ou trata o FA1 (até 3 tentativas) |
| 3 | `solicitarNovoCodigo()` | FA1.5 | Gera e envia um novo código |
| 4 | `selecionarPlano(idPlano)` e `confirmarPlano()` | 6 | Cria a assinatura e solicita as preferências (passo 7) |
| 5 | `informarPreferencias(preferencias)` | 8 | Armazena as preferências (passo 9) e apresenta os pratos (passo 10) |
| 6 | `selecionarPrato(idItem, quantidade)` | 11 | Adiciona o prato ao pedido (passo 12) ou trata o FA2 |
| 7 | `selecionarAcompanhamento(idItem, quantidade)` | 14 | Adiciona o acompanhamento ao pedido (passo 15) |
| 8 | `selecionarSobremesa(idItem, quantidade)` | 17 | Adiciona a sobremesa ao pedido (passo 18) ou trata o FA2 |
| 9 | `confirmarSelecao()` | 19 | Apresenta a composição do pedido e solicita o endereço (passos 19 e 20) |
| 10 | `informarEndereco(...)` e `confirmarEndereco()` | 21 | Armazena o endereço na assinatura, muda o status e apresenta o valor total (passos 22 a 24) |
| 11 | `informarDadosCartao(...)` e `confirmarPagamento()` | 25 | Solicita autorização, registra o pagamento, ativa a assinatura e confirma (passos 26 a 31) ou trata o FA3 |
| 12 | `cancelarAssinatura()` | FA3.6 | Encerra o processo sem ativar o plano |

Estímulo do ator secundário **Operadora de Cartão de Crédito**: resposta a `autorizarPagamento(...)` com o código de autorização ou a recusa (passo 27 / FA3.1).

---

## 5. Diagramas de sequência

> **Convenções:** seta cheia = mensagem síncrona com a assinatura do método; seta tracejada = retorno, desenhada **apenas quando o método devolve um valor** (métodos `void` só encerram a ativação); `«create»` = criação de objeto; `alt`, `opt` e `loop` = fragmentos combinados da UML 2, com a condição de guarda (o Mermaid a exibe entre colchetes). As respostas apresentadas ao Assinante são mensagens da tela para ela mesma (`exibir...`), pois são operações da classe `TelaAssinatura`. A numeração das mensagens é automática.

### DS1 – Validar celular (passos 1 a 4 e FA1)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant AS as :Assinantes
        participant S as a:Assinante
        participant CC as cod:CodigoConfirmacao
    end
    box Fronteira
        participant SMS as :InterfaceSMS
    end

    A->>T: informarCelular(celular)
    T->>+C: iniciarAssinatura(celular: String): void
    C->>+AS: buscarPorCelular(celular: String): Assinante
    AS-->>-C: a
    opt a == null
        C->>S: «create» Assinante(celular: String)
        C->>AS: adicionar(a: Assinante): void
    end
    C->>+S: gerarCodigoConfirmacao(): CodigoConfirmacao
    S->>CC: «create» CodigoConfirmacao()
    S-->>-C: cod
    C->>+CC: getCodigo(): String
    CC-->>-C: codigo
    C->>SMS: enviarCodigo(celular: String, codigo: String): void
    deactivate C
    T->>T: exibirMensagem("Informe o código recebido por SMS")

    loop (1, 3) enquanto resultado == INVALIDO
        A->>T: informarCodigo(codigo)
        T->>+C: validarCodigo(codigo: String): ResultadoValidacao
        C->>+S: validarCodigo(codigo: String): ResultadoValidacao
        S->>+CC: validar(codigo: String): ResultadoValidacao
        Note right of CC: incrementa quantidadeTentativas<br/>3ª tentativa inválida = BLOQUEADO
        CC-->>-S: resultado
        S-->>-C: resultado
        C-->>-T: resultado
        opt FA1.2/FA1.3 - resultado == INVALIDO
            T->>T: exibirMensagem("Código inválido. Tente novamente")
        end
    end

    alt resultado == VALIDO
        Note over T: segue para a escolha do plano (DS2)
    else FA1.5 - resultado == BLOQUEADO
        T->>T: exibirMensagem("Limite de tentativas atingido. Solicite um novo código")
        A->>T: solicitarNovoCodigo()
        T->>+C: reenviarCodigo(): void
        C->>+S: gerarCodigoConfirmacao(): CodigoConfirmacao
        S->>CC: «create» CodigoConfirmacao()
        S-->>-C: novoCod
        C->>+CC: getCodigo(): String
        CC-->>-C: codigo
        C->>SMS: enviarCodigo(celular: String, codigo: String): void
        deactivate C
        T->>T: exibirMensagem("Novo código enviado")
        Note over A,T: retorna ao passo 3 (novo ciclo de até 3 tentativas)
    end
```

### DS2 – Escolher plano e preferências alimentares (passos 5 a 9)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant PLS as :PlanosAssinatura
        participant PL as p:PlanoAssinatura
        participant S as a:Assinante
        participant AT as as:Assinatura
        participant PE as ped:Pedido
        participant PA as pref:PreferenciaAlimentar
    end

    Note over T: após o código VALIDO (DS1), a tela solicita os planos (passo 5)
    T->>+C: listarPlanos(): List<PlanoAssinatura>
    C->>+PLS: listarPlanosAtivos(): List<PlanoAssinatura>
    loop para cada p em planos
        PLS->>PL: isAtivo(): boolean
    end
    PLS-->>-C: planos
    C-->>-T: planos
    T->>T: exibirPlanos(planos) [quantidade, periodicidade e valor]

    A->>T: selecionarPlano(idPlano)
    A->>T: confirmarPlano()
    T->>+C: selecionarPlano(idPlano: int): void
    C->>+PLS: buscarPlano(idPlano: int): PlanoAssinatura
    PLS-->>-C: p
    C->>+S: contratarPlano(p: PlanoAssinatura): Assinatura
    S->>AT: «create» Assinatura(a: Assinante, p: PlanoAssinatura)
    Note right of AT: status = PENDENTE
    AT->>PE: «create» Pedido()
    Note right of PE: status = EM_MONTAGEM
    S-->>-C: as
    deactivate C
    T->>T: exibirPreferencias()

    A->>T: informarPreferencias(preferencias)
    T->>+C: registrarPreferencias(nomes: List<String>): void
    loop para cada nome em nomes
        C->>+S: adicionarPreferencia(nome: String): void
        S->>PA: «create» PreferenciaAlimentar(nome: String)
        deactivate S
    end
    deactivate C
    Note over T: segue para a seleção de pratos (DS3)
```

### DS3 – Selecionar pratos principais (passos 10 a 12 e FA2)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant S as a:Assinante
        participant CD as :Cardapio
        participant PP as prato:PratoPrincipal
        participant AT as as:Assinatura
        participant PL as p:PlanoAssinatura
        participant PE as ped:Pedido
        participant IT as ip:ItemPrato
        participant IP as novo:ItemPrato
    end

    T->>+C: listarPratos(): List<PratoPrincipal>
    C->>+S: getPreferencias(): List<PreferenciaAlimentar>
    S-->>-C: prefs
    C->>+CD: listarPratosDisponiveis(prefs: List<PreferenciaAlimentar>): List<PratoPrincipal>
    loop para cada prato em itens do cardápio
        CD->>PP: isDisponivel(): boolean
        CD->>PP: atendePreferencias(prefs: List<PreferenciaAlimentar>): boolean
    end
    CD-->>-C: pratos
    C-->>-T: pratos
    T->>T: exibirPratos(pratos)

    loop enquanto o Assinante seleciona pratos
        A->>T: selecionarPrato(idItem, quantidade)
        T->>+C: adicionarPrato(idItem: int, quantidade: int): boolean
        C->>+CD: buscarPrato(idItem: int): PratoPrincipal
        CD-->>-C: prato
        C->>+AT: adicionarPrato(prato: PratoPrincipal, quantidade: int): boolean
        AT->>+PL: getQuantidadeRefeicoes(): int
        PL-->>-AT: limite
        AT->>+PE: adicionarPrato(prato: PratoPrincipal, quantidade: int, limite: int): boolean
        PE->>+PE: totalPratos(): int
        loop para cada ItemPrato já adicionado
            PE->>IT: getQuantidade(): int
        end
        deactivate PE
        alt totalPratos + quantidade <= limite
            PE->>IP: «create» ItemPrato(prato: PratoPrincipal, quantidade: int)
            PE-->>AT: true
        else FA2 - totalPratos + quantidade > limite
            PE-->>AT: false
        end
        deactivate PE
        AT-->>-C: adicionado
        C-->>-T: adicionado
        alt adicionado
            T->>T: atualizarContador(totalSelecionado: int, limite: int)
        else FA2.2/FA2.3 - não adicionado
            T->>T: exibirMensagem("Seu plano permite até 'limite' refeições. Ajuste a seleção")
        end
    end
```

### DS4 – Selecionar acompanhamentos e sobremesas (passos 13 a 18 e FA2)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant CD as :Cardapio
        participant AT as as:Assinatura
        participant PL as p:PlanoAssinatura
        participant PE as ped:Pedido
        participant IA as novo:ItemAcompanhamento
        participant ISX as is:ItemSobremesa
        participant IS as nova:ItemSobremesa
    end

    T->>+C: listarAcompanhamentos(): List<Acompanhamento>
    C->>+CD: listarAcompanhamentos(): List<Acompanhamento>
    CD-->>-C: acompanhamentos
    C-->>-T: acompanhamentos
    T->>T: exibirAcompanhamentos(acompanhamentos)

    loop enquanto o Assinante seleciona acompanhamentos
        A->>T: selecionarAcompanhamento(idItem, quantidade)
        T->>+C: adicionarAcompanhamento(idItem: int, quantidade: int): void
        C->>+CD: buscarAcompanhamento(idItem: int): Acompanhamento
        CD-->>-C: acomp
        C->>+AT: adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int): void
        AT->>+PE: adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int): void
        PE->>IA: «create» ItemAcompanhamento(acomp: Acompanhamento, quantidade: int)
        deactivate PE
        deactivate AT
        deactivate C
    end

    T->>+C: listarSobremesas(): List<Sobremesa>
    C->>+CD: listarSobremesas(): List<Sobremesa>
    CD-->>-C: sobremesas
    C-->>-T: sobremesas
    T->>T: exibirSobremesas(sobremesas)

    loop enquanto o Assinante seleciona sobremesas
        A->>T: selecionarSobremesa(idItem, quantidade)
        T->>+C: adicionarSobremesa(idItem: int, quantidade: int): boolean
        C->>+CD: buscarSobremesa(idItem: int): Sobremesa
        CD-->>-C: sobremesa
        C->>+AT: adicionarSobremesa(sobremesa: Sobremesa, quantidade: int): boolean
        AT->>+PL: getQuantidadeRefeicoes(): int
        PL-->>-AT: limite
        AT->>+PE: adicionarSobremesa(sobremesa: Sobremesa, quantidade: int, limite: int): boolean
        PE->>+PE: totalSobremesas(): int
        loop para cada ItemSobremesa já adicionado
            PE->>ISX: getQuantidade(): int
        end
        deactivate PE
        alt totalSobremesas + quantidade <= limite
            PE->>IS: «create» ItemSobremesa(sobremesa: Sobremesa, quantidade: int)
            PE-->>AT: true
        else FA2 - totalSobremesas + quantidade > limite
            PE-->>AT: false
        end
        deactivate PE
        AT-->>-C: adicionado
        C-->>-T: adicionado
        alt adicionado
            T->>T: atualizarContador(totalSelecionado: int, limite: int)
        else FA2.2/FA2.3 - não adicionado
            T->>T: exibirMensagem("Seu plano permite até 'limite' sobremesas. Ajuste a seleção")
        end
    end
```

### DS5 – Conferir pedido e informar endereço de entrega (passos 19 a 24)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant S as a:Assinante
        participant AT as as:Assinatura
        participant PL as p:PlanoAssinatura
        participant PE as ped:Pedido
        participant IT as item:ItemPedido
        participant IC as :ItemCardapio
        participant EN as end:EnderecoEntrega
    end

    A->>T: confirmarSelecao()
    T->>+C: obterResumoPedido(): String
    C->>+AT: gerarResumoPedido(): String
    AT->>+PE: gerarResumo(): String
    loop para cada item em itens do pedido
        PE->>+IT: getDescricao(): String
        Note right of IT: mensagem polimórfica:<br/>cada subclasse de ItemPedido<br/>monta a própria descrição
        IT->>+IC: getNome(): String
        IC-->>-IT: nome
        IT-->>-PE: descricao
    end
    PE-->>-AT: resumo
    AT-->>-C: resumo
    C-->>-T: resumo
    T->>T: exibirResumo(resumo)
    T->>T: solicitarEndereco()

    A->>T: informarEndereco(cep, logradouro, numero, complemento, bairro, cidade)
    A->>T: confirmarEndereco()
    T->>+C: registrarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String): double
    C->>+S: adicionarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String): EnderecoEntrega
    S->>EN: «create» EnderecoEntrega(cep, logradouro, numero, complemento, bairro, cidade)
    S-->>-C: end
    C->>+AT: definirEnderecoEntrega(end: EnderecoEntrega): void
    Note right of AT: passo 22: a assinatura passa a<br/>conhecer o endereço de entrega
    deactivate AT
    C->>+AT: aguardarPagamento(): void
    AT->>AT: alterarStatus(AGUARDANDO_PAGAMENTO)
    deactivate AT
    C->>+AT: calcularValorTotal(): double
    AT->>+PL: getValorMensal(): double
    PL-->>-AT: valor
    AT->>PE: definirValorTotal(valor: double): void
    AT-->>-C: valorTotal
    C-->>-T: valorTotal
    T->>T: exibirValorTotal(valorTotal) e solicita os dados do cartão
```

### DS6 – Pagar e confirmar a assinatura (passos 25 a 32 e FA3)

```mermaid
sequenceDiagram
    autonumber
    actor A as Assinante
    box Fronteira
        participant T as :TelaAssinatura
    end
    box Controle
        participant C as :ControladorAssinatura
    end
    box Entidade
        participant S as a:Assinante
        participant CR as cartao:CartaoCredito
        participant AT as as:Assinatura
        participant PL as p:PlanoAssinatura
        participant PG as pag:Pagamento
        participant PE as ped:Pedido
        participant E as ent:Entrega
        participant EN as end:EnderecoEntrega
    end
    box Fronteira
        participant IO as :InterfaceOperadoraCartao
    end
    actor OP as Operadora de Cartão de Crédito

    A->>T: informarDadosCartao(nomeTitular, numero, validade, cvv)
    A->>T: confirmarPagamento()
    T->>+C: efetuarPagamento(nomeTitular: String, numero: String, validade: String, cvv: String): boolean
    C->>+S: cadastrarCartao(nomeTitular: String, numero: String, validade: String): CartaoCredito
    S->>CR: «create» CartaoCredito(nomeTitular, numero, validade)
    S-->>-C: cartao
    C->>+AT: registrarPagamento(cartao: CartaoCredito): Pagamento
    AT->>PG: «create» Pagamento(valor: double, cartao: CartaoCredito)
    Note right of PG: status = PENDENTE
    AT-->>-C: pag
    C->>+IO: solicitarAutorizacao(cartao: CartaoCredito, cvv: String, valor: double): String
    IO->>OP: autorizarPagamento(numero, validade, cvv, valor)
    OP-->>IO: codigoAutorizacao ou recusa
    IO-->>-C: codigoAutorizacao

    alt codigoAutorizacao != null (pagamento autorizado)
        C->>PG: confirmar(codigoAutorizacao: String): void
        Note right of PG: passo 28: status = AUTORIZADO
        C->>+AT: ativar(): String
        AT->>AT: alterarStatus(ATIVA)
        AT->>+PE: aprovar(end: EnderecoEntrega): void
        PE->>PE: alterarStatus(APROVADO)
        PE->>+E: «create» Entrega(end: EnderecoEntrega)
        E->>E: calcularDataPrevista(): LocalDate
        deactivate E
        deactivate PE
        AT->>AT: gerarProtocolo(): String
        AT-->>-C: protocolo
        C-->>T: true
        T->>C: obterConfirmacao(): String
        C->>+AT: gerarConfirmacao(): String
        AT->>PL: getNome(): String
        AT->>PL: getPeriodicidadeEntrega(): String
        AT->>PE: gerarResumo(): String
        AT->>EN: getDescricao(): String
        AT->>E: getDataPrevista(): LocalDate
        AT-->>-C: confirmacao
        C-->>T: confirmacao
        T->>T: exibirConfirmacao(confirmacao) [plano, refeições, periodicidade, endereço, 1ª entrega, protocolo]
    else FA3 - codigoAutorizacao == null (pagamento não autorizado)
        C->>PG: recusar(): void
        Note right of PG: status = RECUSADO
        C-->>T: false
        T->>T: exibirMensagem("Pagamento não aprovado. Informe outro cartão ou tente novamente")
        Note over AT: FA3.3: assinatura permanece AGUARDANDO_PAGAMENTO
        alt FA3.4/FA3.5 - Assinante tenta novamente
            A->>T: informarDadosCartao(...) - retorna ao passo 25
        else FA3.6 - Assinante desiste
            A->>T: cancelarAssinatura()
            T->>C: cancelarAssinatura(): void
            C->>+AT: cancelar(): void
            AT->>AT: alterarStatus(CANCELADA)
            AT->>PE: cancelar(): void
            deactivate AT
            T->>T: exibirMensagem("Assinatura encerrada sem ativação do plano")
        end
    end
    deactivate C
```

---

## 6. Diagrama de classes de projeto

Classes, atributos, métodos e relacionamentos obtidos a partir dos seis diagramas de sequência. Atributos que guardam referência para outro objeto não foram repetidos dentro das classes porque já aparecem como associações. Setas contínuas indicam associação navegável; setas tracejadas indicam dependência (o objeto só é recebido como parâmetro ou usado como variável local).

```mermaid
classDiagram
    direction TB

    class TelaAssinatura {
        <<boundary>>
        +informarCelular(celular: String) void
        +informarCodigo(codigo: String) void
        +solicitarNovoCodigo() void
        +selecionarPlano(idPlano: int) void
        +confirmarPlano() void
        +informarPreferencias(preferencias: List~String~) void
        +selecionarPrato(idItem: int, quantidade: int) void
        +selecionarAcompanhamento(idItem: int, quantidade: int) void
        +selecionarSobremesa(idItem: int, quantidade: int) void
        +confirmarSelecao() void
        +informarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String) void
        +confirmarEndereco() void
        +informarDadosCartao(nomeTitular: String, numero: String, validade: String, cvv: String) void
        +confirmarPagamento() void
        +cancelarAssinatura() void
        -exibirPlanos(planos: List~PlanoAssinatura~) void
        -exibirPreferencias() void
        -exibirPratos(pratos: List~PratoPrincipal~) void
        -exibirAcompanhamentos(lista: List~Acompanhamento~) void
        -exibirSobremesas(lista: List~Sobremesa~) void
        -atualizarContador(total: int, limite: int) void
        -exibirResumo(resumo: String) void
        -solicitarEndereco() void
        -exibirValorTotal(valor: double) void
        -exibirConfirmacao(confirmacao: String) void
        -exibirMensagem(mensagem: String) void
    }

    class InterfaceSMS {
        <<boundary>>
        +enviarCodigo(celular: String, codigo: String) void
    }

    class InterfaceOperadoraCartao {
        <<boundary>>
        +solicitarAutorizacao(cartao: CartaoCredito, cvv: String, valor: double) String
    }

    class ControladorAssinatura {
        <<control>>
        +iniciarAssinatura(celular: String) void
        +validarCodigo(codigo: String) ResultadoValidacao
        +reenviarCodigo() void
        +listarPlanos() List~PlanoAssinatura~
        +selecionarPlano(idPlano: int) void
        +registrarPreferencias(nomes: List~String~) void
        +listarPratos() List~PratoPrincipal~
        +adicionarPrato(idItem: int, quantidade: int) boolean
        +listarAcompanhamentos() List~Acompanhamento~
        +adicionarAcompanhamento(idItem: int, quantidade: int) void
        +listarSobremesas() List~Sobremesa~
        +adicionarSobremesa(idItem: int, quantidade: int) boolean
        +obterResumoPedido() String
        +registrarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String) double
        +efetuarPagamento(nomeTitular: String, numero: String, validade: String, cvv: String) boolean
        +obterConfirmacao() String
        +cancelarAssinatura() void
    }

    class Assinantes {
        <<collection>>
        -assinantes: List~Assinante~
        +buscarPorCelular(celular: String) Assinante
        +adicionar(a: Assinante) void
    }

    class PlanosAssinatura {
        <<collection>>
        -planos: List~PlanoAssinatura~
        +listarPlanosAtivos() List~PlanoAssinatura~
        +buscarPlano(idPlano: int) PlanoAssinatura
    }

    class Cardapio {
        <<entity>>
        -idCardapio: int
        -dataInicio: LocalDate
        -dataFim: LocalDate
        -ativo: boolean
        +listarPratosDisponiveis(prefs: List~PreferenciaAlimentar~) List~PratoPrincipal~
        +listarAcompanhamentos() List~Acompanhamento~
        +listarSobremesas() List~Sobremesa~
        +buscarPrato(idItem: int) PratoPrincipal
        +buscarAcompanhamento(idItem: int) Acompanhamento
        +buscarSobremesa(idItem: int) Sobremesa
    }

    class Assinante {
        <<entity>>
        -idAssinante: int
        -nome: String
        -celular: String
        +Assinante(celular: String)
        +gerarCodigoConfirmacao() CodigoConfirmacao
        +validarCodigo(codigo: String) ResultadoValidacao
        +contratarPlano(p: PlanoAssinatura) Assinatura
        +adicionarPreferencia(nome: String) void
        +getPreferencias() List~PreferenciaAlimentar~
        +adicionarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String) EnderecoEntrega
        +cadastrarCartao(nomeTitular: String, numero: String, validade: String) CartaoCredito
    }

    class CodigoConfirmacao {
        <<entity>>
        -idCodigo: int
        -codigo: String
        -dataEnvio: LocalDateTime
        -dataExpiracao: LocalDateTime
        -quantidadeTentativas: int
        -validado: boolean
        +CodigoConfirmacao()
        +validar(codigo: String) ResultadoValidacao
        +getCodigo() String
    }

    class PreferenciaAlimentar {
        <<entity>>
        -idPreferencia: int
        -nome: String
        -descricao: String
        +PreferenciaAlimentar(nome: String)
        +getNome() String
    }

    class PlanoAssinatura {
        <<entity>>
        -idPlano: int
        -nome: String
        -quantidadeRefeicoes: int
        -periodicidadeEntrega: String
        -valorMensal: double
        -ativo: boolean
        +isAtivo() boolean
        +getNome() String
        +getQuantidadeRefeicoes() int
        +getPeriodicidadeEntrega() String
        +getValorMensal() double
    }

    class Assinatura {
        <<entity>>
        -idAssinatura: int
        -dataContratacao: LocalDate
        -status: StatusAssinatura
        -protocolo: String
        +Assinatura(a: Assinante, p: PlanoAssinatura)
        +adicionarPrato(prato: PratoPrincipal, quantidade: int) boolean
        +adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int) void
        +adicionarSobremesa(sobremesa: Sobremesa, quantidade: int) boolean
        +gerarResumoPedido() String
        +definirEnderecoEntrega(end: EnderecoEntrega) void
        +aguardarPagamento() void
        +calcularValorTotal() double
        +registrarPagamento(cartao: CartaoCredito) Pagamento
        +ativar() String
        +gerarConfirmacao() String
        +cancelar() void
        -alterarStatus(status: StatusAssinatura) void
        -gerarProtocolo() String
    }

    class Pedido {
        <<entity>>
        -idPedido: int
        -dataCriacao: LocalDateTime
        -status: StatusPedido
        -valorTotal: double
        +Pedido()
        +adicionarPrato(prato: PratoPrincipal, quantidade: int, limite: int) boolean
        +adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int) void
        +adicionarSobremesa(sobremesa: Sobremesa, quantidade: int, limite: int) boolean
        +gerarResumo() String
        +definirValorTotal(valor: double) void
        +aprovar(end: EnderecoEntrega) void
        +cancelar() void
        -totalPratos() int
        -totalSobremesas() int
        -alterarStatus(status: StatusPedido) void
    }

    class ItemPedido {
        <<abstract>>
        #quantidade: int
        +getQuantidade() int
        +getDescricao()* String
    }
    class ItemPrato {
        +ItemPrato(prato: PratoPrincipal, quantidade: int)
        +getDescricao() String
    }
    class ItemAcompanhamento {
        +ItemAcompanhamento(acomp: Acompanhamento, quantidade: int)
        +getDescricao() String
    }
    class ItemSobremesa {
        +ItemSobremesa(sobremesa: Sobremesa, quantidade: int)
        +getDescricao() String
    }

    class ItemCardapio {
        <<abstract>>
        -idItemCardapio: int
        -nome: String
        -descricao: String
        -calorias: int
        -disponivel: boolean
        +getNome() String
        +isDisponivel() boolean
    }
    class PratoPrincipal {
        +atendePreferencias(prefs: List~PreferenciaAlimentar~) boolean
    }
    class Acompanhamento
    class Sobremesa

    class EnderecoEntrega {
        <<entity>>
        -idEndereco: int
        -cep: String
        -logradouro: String
        -numero: String
        -complemento: String
        -bairro: String
        -cidade: String
        +EnderecoEntrega(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String)
        +getDescricao() String
    }

    class Entrega {
        <<entity>>
        -idEntrega: int
        -dataPrevista: LocalDate
        -dataRealizada: LocalDate
        -status: StatusEntrega
        +Entrega(end: EnderecoEntrega)
        +getDataPrevista() LocalDate
        -calcularDataPrevista() LocalDate
    }

    class CartaoCredito {
        <<entity>>
        -idCartao: int
        -nomeTitular: String
        -numero: String
        -validade: String
        -bandeira: String
        +CartaoCredito(nomeTitular: String, numero: String, validade: String)
    }

    class Pagamento {
        <<entity>>
        -idPagamento: int
        -dataPagamento: LocalDateTime
        -valor: double
        -status: StatusPagamento
        -codigoAutorizacao: String
        +Pagamento(valor: double, cartao: CartaoCredito)
        +confirmar(codigoAutorizacao: String) void
        +recusar() void
    }

    class StatusAssinatura {
        <<enumeration>>
        PENDENTE
        AGUARDANDO_PAGAMENTO
        ATIVA
        CANCELADA
    }
    class StatusPedido {
        <<enumeration>>
        EM_MONTAGEM
        APROVADO
        CANCELADO
    }
    class StatusPagamento {
        <<enumeration>>
        PENDENTE
        AUTORIZADO
        RECUSADO
    }
    class StatusEntrega {
        <<enumeration>>
        AGENDADA
        REALIZADA
    }
    class ResultadoValidacao {
        <<enumeration>>
        VALIDO
        INVALIDO
        BLOQUEADO
    }

    %% Fronteira e controle
    TelaAssinatura "1" --> "1" ControladorAssinatura : envia estímulos
    ControladorAssinatura "1" --> "1" Assinantes : consulta
    ControladorAssinatura "1" --> "1" PlanosAssinatura : consulta
    ControladorAssinatura "1" --> "1" Cardapio : consulta
    ControladorAssinatura "1" --> "1" InterfaceSMS : envia código
    ControladorAssinatura "1" --> "1" InterfaceOperadoraCartao : solicita autorização
    ControladorAssinatura "1" --> "0..1" Assinante : assinanteAtual
    ControladorAssinatura "1" --> "0..1" Assinatura : assinaturaAtual
    ControladorAssinatura "1" --> "0..1" Pagamento : pagamentoAtual
    ControladorAssinatura ..> CodigoConfirmacao : usa getCodigo
    ControladorAssinatura ..> EnderecoEntrega : repassa
    ControladorAssinatura ..> CartaoCredito : repassa
    InterfaceOperadoraCartao ..> CartaoCredito : usa

    %% Coleções
    Assinantes "1" o-- "0..*" Assinante : contém
    PlanosAssinatura "1" o-- "0..*" PlanoAssinatura : contém
    Cardapio "0..*" o-- "1..*" ItemCardapio : disponibiliza

    %% Entidades
    Assinante "1" --> "0..*" CodigoConfirmacao : recebe
    Assinante "1" --> "0..*" PreferenciaAlimentar : registra
    Assinante "1" --> "0..*" Assinatura : contrata
    Assinante "1" --> "0..*" EnderecoEntrega : possui
    Assinante "1" --> "0..*" CartaoCredito : cadastra
    Assinatura "0..*" --> "1" PlanoAssinatura : utiliza
    Assinatura "0..*" --> "0..1" EnderecoEntrega : é entregue em
    Assinatura "1" --> "1..*" Pedido : gera
    Assinatura "1" --> "0..*" Pagamento : registra
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
    Pedido "1" *-- "0..*" ItemPedido : contém
    Pedido "1" --> "0..1" Entrega : gera
    Entrega "0..*" --> "1" EnderecoEntrega : ocorre em
    ItemPrato "0..*" --> "1" PratoPrincipal : referencia
    ItemAcompanhamento "0..*" --> "1" Acompanhamento : referencia
    ItemSobremesa "0..*" --> "1" Sobremesa : referencia
    PratoPrincipal "0..*" --> "0..*" PreferenciaAlimentar : compatível com

    %% Generalizações
    ItemPedido <|-- ItemPrato
    ItemPedido <|-- ItemAcompanhamento
    ItemPedido <|-- ItemSobremesa
    ItemCardapio <|-- PratoPrincipal
    ItemCardapio <|-- Acompanhamento
    ItemCardapio <|-- Sobremesa
```

**Versão em imagem (alta resolução), para leitura sem zoom:
<img width="3984" height="3558" alt="DiagramaClassesProjeto" src="https://github.com/user-attachments/assets/04092018-eb8d-4d02-9bae-6433d298dced" />
**

<!-- Ao editar a Wiki, arraste o arquivo DiagramaClassesProjeto.png para esta linha. -->

## 7. Classes de projeto novas

Classes que não existiam no modelo de domínio e surgiram ao distribuir as responsabilidades nos diagramas de sequência:

| Classe | Estereótipo | Por que surgiu |
|---|---|---|
| `TelaAssinatura` | «boundary» | Objeto de fronteira do ator Assinante. Uma única classe de fronteira representa todas as telas do protótipo, conforme a regra de um objeto de fronteira por ator. |
| `InterfaceOperadoraCartao` | «boundary» | Objeto de fronteira do ator secundário. Substitui a classe `OperadoraCartao` do domínio, já que a operadora é externa ao sistema. |
| `InterfaceSMS` | «boundary» | Encapsula o envio do SMS (no domínio o SMS era só o meio de envio do código). |
| `ControladorAssinatura` | «control» | Controlador do caso de uso: recebe os estímulos da tela e coordena as entidades. Guarda o assinante, a assinatura e o pagamento do processo em andamento. |
| `Assinantes` | «collection» | Necessária para buscar o assinante pelo celular e guardar novos assinantes. |
| `PlanosAssinatura` | «collection» | Necessária para listar os planos ativos e buscar o plano escolhido. |
| `ItemPedido` | abstrata | Superclasse de `ItemPrato`, `ItemAcompanhamento` e `ItemSobremesa`. Permite que o `Pedido` tenha uma única composição com seus itens e monte o resumo com a mensagem polimórfica `getDescricao()`. |
| `ResultadoValidacao` | «enumeration» | Resultado da validação do código (VALIDO, INVALIDO, BLOQUEADO), usado para tratar o FA1. |
| `StatusEntrega` | «enumeration» | Situação da entrega (AGENDADA, REALIZADA), no lugar do atributo texto livre. |

## 8. Mapeamento das mensagens para os métodos das classes

Regra usada: toda mensagem recebida por um objeto vira um método da classe desse objeto (inclusive as mensagens que o objeto envia para si mesmo, que viram métodos privados).

| Mensagem no diagrama de sequência | DS | Classe que recebe (método) |
|---|---|---|
| `informarCelular`, `informarCodigo`, `solicitarNovoCodigo`, `selecionarPlano`, `confirmarPlano`, `informarPreferencias`, `selecionarPrato`, `selecionarAcompanhamento`, `selecionarSobremesa`, `confirmarSelecao`, `informarEndereco`, `confirmarEndereco`, `informarDadosCartao`, `confirmarPagamento`, `cancelarAssinatura` | 1 a 6 | `TelaAssinatura` (públicos, estímulos do ator) |
| `exibirMensagem`, `exibirPlanos`, `exibirPreferencias`, `exibirPratos`, `atualizarContador`, `exibirAcompanhamentos`, `exibirSobremesas`, `exibirResumo`, `solicitarEndereco`, `exibirValorTotal`, `exibirConfirmacao` | 1 a 6 | `TelaAssinatura` (privados, mensagens para si mesma) |
| `iniciarAssinatura(celular)`, `validarCodigo(codigo)`, `reenviarCodigo()` | 1 | `ControladorAssinatura` |
| `listarPlanos()`, `selecionarPlano(idPlano)`, `registrarPreferencias(nomes)` | 2 | `ControladorAssinatura` |
| `listarPratos()`, `adicionarPrato(idItem, quantidade)` | 3 | `ControladorAssinatura` |
| `listarAcompanhamentos()`, `adicionarAcompanhamento(...)`, `listarSobremesas()`, `adicionarSobremesa(...)` | 4 | `ControladorAssinatura` |
| `obterResumoPedido()`, `registrarEndereco(...)` | 5 | `ControladorAssinatura` |
| `efetuarPagamento(...)`, `obterConfirmacao()`, `cancelarAssinatura()` | 6 | `ControladorAssinatura` |
| `enviarCodigo(celular, codigo)` | 1 | `InterfaceSMS` |
| `solicitarAutorizacao(cartao, cvv, valor)` | 6 | `InterfaceOperadoraCartao` |
| `buscarPorCelular(celular)`, `adicionar(a)` | 1 | `Assinantes` |
| `listarPlanosAtivos()`, `buscarPlano(idPlano)` | 2 | `PlanosAssinatura` |
| `listarPratosDisponiveis(prefs)`, `buscarPrato(idItem)` | 3 | `Cardapio` |
| `listarAcompanhamentos()`, `buscarAcompanhamento(idItem)`, `listarSobremesas()`, `buscarSobremesa(idItem)` | 4 | `Cardapio` |
| `Assinante(celular)`, `gerarCodigoConfirmacao()`, `validarCodigo(codigo)` | 1 | `Assinante` |
| `contratarPlano(p)`, `adicionarPreferencia(nome)`, `getPreferencias()` | 2, 3 | `Assinante` |
| `adicionarEndereco(...)`, `cadastrarCartao(...)` | 5, 6 | `Assinante` |
| `CodigoConfirmacao()`, `getCodigo()`, `validar(codigo)` | 1 | `CodigoConfirmacao` |
| `PreferenciaAlimentar(nome)` | 2 | `PreferenciaAlimentar` |
| `isAtivo()`, `getQuantidadeRefeicoes()`, `getValorMensal()`, `getNome()`, `getPeriodicidadeEntrega()` | 2 a 6 | `PlanoAssinatura` |
| `Assinatura(a, p)`, `adicionarPrato`, `adicionarAcompanhamento`, `adicionarSobremesa` | 2 a 4 | `Assinatura` |
| `gerarResumoPedido()`, `definirEnderecoEntrega(end)`, `aguardarPagamento()`, `alterarStatus(status)`, `calcularValorTotal()` | 5 | `Assinatura` |
| `registrarPagamento(cartao)`, `ativar()`, `gerarProtocolo()`, `gerarConfirmacao()`, `cancelar()` | 6 | `Assinatura` |
| `Pedido()`, `adicionarPrato(..., limite)`, `totalPratos()`, `adicionarAcompanhamento(...)`, `adicionarSobremesa(..., limite)`, `totalSobremesas()` | 2 a 4 | `Pedido` |
| `gerarResumo()`, `definirValorTotal(valor)`, `aprovar(end)`, `alterarStatus(status)`, `cancelar()` | 5, 6 | `Pedido` |
| `getQuantidade()` | 3, 4 | `ItemPedido` (herdado pelas subclasses) |
| `ItemPrato(...)`, `ItemAcompanhamento(...)`, `ItemSobremesa(...)`, `getDescricao()` | 3 a 5 | subclasses de `ItemPedido` |
| `isDisponivel()`, `atendePreferencias(prefs)` | 3 | `ItemCardapio` / `PratoPrincipal` |
| `getNome()` | 5 | `ItemCardapio` |
| `EnderecoEntrega(...)`, `getDescricao()` | 5, 6 | `EnderecoEntrega` |
| `CartaoCredito(...)` | 6 | `CartaoCredito` |
| `Pagamento(valor, cartao)`, `confirmar(codigoAutorizacao)`, `recusar()` | 6 | `Pagamento` |
| `Entrega(end)`, `calcularDataPrevista()`, `getDataPrevista()` | 6 | `Entrega` |

## 9. Relacionamentos derivados dos diagramas de sequência

| Relacionamento | Tipo | De onde vem |
|---|---|---|
| `TelaAssinatura` → `ControladorAssinatura` | Associação navegável | A tela envia todos os estímulos ao controlador. |
| `ControladorAssinatura` → `Assinantes`, `PlanosAssinatura`, `Cardapio`, `InterfaceSMS`, `InterfaceOperadoraCartao` | Associação navegável | O controlador envia mensagens a esses objetos durante todo o caso de uso. |
| `ControladorAssinatura` → `Assinante`, `Assinatura`, `Pagamento` (0..1) | Associação navegável | O controlador guarda os objetos do processo em andamento entre um estímulo e outro. |
| `ControladorAssinatura` ⇢ `CodigoConfirmacao`, `EnderecoEntrega`, `CartaoCredito` | Dependência | O controlador só recebe esses objetos como retorno e os usa ou repassa na mesma operação (DS1, DS5 e DS6). |
| `Assinantes` ◇ `Assinante`, `PlanosAssinatura` ◇ `PlanoAssinatura`, `Cardapio` ◇ `ItemCardapio` | Agregação | As coleções guardam os objetos, mas eles existem independentemente da coleção. |
| `Assinante` → `CodigoConfirmacao`, `PreferenciaAlimentar`, `Assinatura`, `EnderecoEntrega`, `CartaoCredito` | Associação navegável | O `Assinante` cria esses objetos («create») e os mantém. |
| `Assinatura` → `PlanoAssinatura` | Associação navegável | A assinatura consulta o limite de refeições, o valor e os dados do plano. |
| `Assinatura` → `EnderecoEntrega` (0..1) | Associação navegável | A assinatura guarda o endereço informado no passo 22 (`definirEnderecoEntrega`) e o usa ao aprovar o pedido e na confirmação. |
| `Assinatura` → `Pedido` e `Assinatura` → `Pagamento` | Associação navegável | A assinatura cria o pedido e o pagamento e repassa mensagens a eles. |
| `Pedido` ◆ `ItemPedido` (0..*) | Composição | O pedido cria os itens e eles não existem fora do pedido. O pedido começa vazio (EM_MONTAGEM), por isso a multiplicidade mínima é 0. |
| `Pedido` → `Entrega`, `Entrega` → `EnderecoEntrega` | Associação navegável | Ao ser aprovado, o pedido cria a entrega no endereço informado. |
| `Pagamento` → `CartaoCredito` | Associação navegável | O pagamento é criado com o cartão informado. |
| `ItemPrato` → `PratoPrincipal` (e equivalentes) | Associação navegável | O item usa o item do cardápio para montar a descrição (`getNome()`). |
| `PratoPrincipal` → `PreferenciaAlimentar` | Associação navegável | Usada em `atendePreferencias(prefs)` para filtrar os pratos. |
| `ItemPedido` ◁ itens e `ItemCardapio` ◁ prato, acompanhamento e sobremesa | Generalização | Herança de `getQuantidade()`, de `getDescricao()` (polimórfico) e dos atributos comuns. |
| `InterfaceOperadoraCartao` ⇢ `CartaoCredito` | Dependência | O cartão só é recebido como parâmetro em `solicitarAutorizacao`. |

## 10. Refinamentos em relação ao modelo de domínio

- `StatusAssinatura` ganhou o valor `AGUARDANDO_PAGAMENTO`, exigido pelos passos 23 e FA3.3 do cenário.
- `OperadoraCartao` passou a ser tratada pela fronteira `InterfaceOperadoraCartao`, já que é um ator externo.
- O CVV é enviado apenas para a operadora em `solicitarAutorizacao` e não é armazenado em `CartaoCredito`.
- Foi criada a superclasse abstrata `ItemPedido` para os itens do pedido, com uma única composição `Pedido ◆ ItemPedido`.
- Foi incluída a associação `Assinatura → EnderecoEntrega`, para que o endereço fique registrado na assinatura no passo 22.
- O atributo `status` de `Entrega` passou a usar a enumeração `StatusEntrega`.
- O limite do plano (FA2) é verificado para pratos principais e sobremesas, como no protótipo (20 refeições e 20 sobremesas no Plano Equilíbrio). Os acompanhamentos não têm limite.
- O `Pagamento` é criado com status PENDENTE antes da autorização e registrado como AUTORIZADO (`confirmar`) depois da resposta da operadora, o que corresponde ao passo 28.

