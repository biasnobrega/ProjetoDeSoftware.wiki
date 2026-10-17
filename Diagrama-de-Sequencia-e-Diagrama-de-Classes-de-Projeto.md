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
2. [Objetos participantes e distribuição de responsabilidades](#2-objetos-participantes-e-distribuição-de-responsabilidades)
3. [Estímulos do ator](#3-estímulos-do-ator)
4. [Diagramas de sequência](#4-diagramas-de-sequência)
5. [Diagrama de classes de projeto](#5-diagrama-de-classes-de-projeto)
6. [Classes de projeto novas](#6-classes-de-projeto-novas)
7. [Mapeamento das mensagens para os métodos das classes](#7-mapeamento-das-mensagens-para-os-métodos-das-classes)
8. [Relacionamentos derivados dos diagramas de sequência](#8-relacionamentos-derivados-dos-diagramas-de-sequência)
9. [Refinamentos em relação ao modelo de domínio](#9-refinamentos-em-relação-ao-modelo-de-domínio)

---

## 1. Cenário de caso de uso

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

Os diagramas a seguir realizam o fluxo principal (passos 1 a 32) e os fluxos alternativos FA1 (código de confirmação inválido), FA2 (quantidade de refeições incompatível com o plano) e FA3 (pagamento não autorizado). Para facilitar a leitura, o cenário foi dividido em seis diagramas de sequência, na mesma ordem das telas do protótipo:

| Diagrama | Passos do cenário | Telas do protótipo | Fluxo alternativo |
|---|---|---|---|
| DS1 – Validar celular | 1 a 4 | Criação da conta, Validação por SMS | FA1 |
| DS2 – Escolher plano e preferências | 5 a 9 | Escolha do Plano Equilíbrio, Preferências alimentares | – |
| DS3 – Selecionar pratos principais | 10 a 12 | Seleção de 20 refeições | FA2 |
| DS4 – Selecionar acompanhamentos e sobremesas | 13 a 18 | Seleção de acompanhamentos, Seleção de 20 sobremesas | FA2 |
| DS5 – Conferir pedido e informar endereço | 19 a 24 | Resumo do pedido, Endereço de entrega | – |
| DS6 – Pagar e confirmar assinatura | 25 a 32 | Pagamento com cartão, Processamento, Assinatura confirmada | FA3 |

## 2. Objetos participantes e distribuição de responsabilidades

Seguindo o roteiro de Bezerra (2015), foi colocado um objeto de **fronteira** para cada ator (e para o serviço externo de SMS), um **controlador** para o caso de uso e os objetos **entidade** do modelo de domínio. Nos diagramas, cada grupo aparece em uma área (box) própria.

| Estereótipo | Objeto | Responsabilidade |
|---|---|---|
| «boundary» | `:TelaAssinatura` | Telas do protótipo. Recebe os estímulos do Assinante e exibe as respostas. |
| «boundary» | `:InterfaceSMS` | Comunicação com o serviço de envio de SMS. |
| «boundary» | `:InterfaceOperadoraCartao` | Comunicação com o ator Operadora de Cartão de Crédito. |
| «control» | `:ControladorAssinatura` | Coordena o caso de uso e repassa cada estímulo para a entidade que tem a informação. |
| «collection» | `:Assinantes` | Coleção dos assinantes cadastrados (busca por celular). |
| «collection» | `:PlanosAssinatura` | Coleção dos planos de assinatura disponíveis. |
| «entity» | `:Cardapio` | Contém os itens do cardápio e filtra pratos, acompanhamentos e sobremesas. |
| «entity» | `Assinante`, `CodigoConfirmacao`, `PreferenciaAlimentar`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `ItemPrato`, `ItemAcompanhamento`, `ItemSobremesa`, `PratoPrincipal`, `Acompanhamento`, `Sobremesa`, `EnderecoEntrega`, `Entrega`, `CartaoCredito`, `Pagamento` | Classes do modelo de domínio (Entrega 2), agora com métodos. |

## 3. Estímulos do ator

Estímulos que o **Assinante** gera na `:TelaAssinatura` e que o sistema deve responder:

| # | Estímulo | Passo | Resposta do sistema |
|---|---|---|---|
| 1 | `informarCelular(celular)` | 1 | Gera o código e envia por SMS (passo 2) |
| 2 | `informarCodigo(codigo)` | 3 | Valida o código (passo 4) ou trata o FA1 |
| 3 | `solicitarNovoCodigo()` | FA1.5 | Gera e envia um novo código |
| 4 | `selecionarPlano(idPlano)` e `confirmarPlano()` | 6 | Cria a assinatura e solicita as preferências (passo 7) |
| 5 | `informarPreferencias(preferencias)` | 8 | Armazena as preferências (passo 9) e apresenta os pratos (passo 10) |
| 6 | `selecionarPrato(idItem, quantidade)` | 11 | Adiciona o prato ao pedido (passo 12) ou trata o FA2 |
| 7 | `selecionarAcompanhamento(idItem, quantidade)` | 14 | Adiciona o acompanhamento ao pedido (passo 15) |
| 8 | `selecionarSobremesa(idItem, quantidade)` | 17 | Adiciona a sobremesa ao pedido (passo 18) ou trata o FA2 |
| 9 | `confirmarSelecao()` | 19 | Apresenta a composição do pedido e solicita o endereço (passos 19 e 20) |
| 10 | `informarEndereco(...)` e `confirmarEndereco()` | 21 | Armazena o endereço, muda o status e apresenta o valor total (passos 22 a 24) |
| 11 | `informarDadosCartao(...)` e `confirmarPagamento()` | 25 | Solicita autorização, registra o pagamento, ativa a assinatura e confirma (passos 26 a 31) ou trata o FA3 |
| 12 | `cancelarAssinatura()` | FA3.6 | Encerra o processo sem ativar o plano |

Estímulo do ator secundário **Operadora de Cartão de Crédito**: resposta a `autorizarPagamento(...)` com o código de autorização ou a recusa (passo 27 / FA3.1).

---

## 4. Diagramas de sequência

> Convenções: seta cheia = mensagem síncrona com a assinatura do método; seta tracejada = retorno; `«create»` = criação de objeto; `alt`, `opt` e `loop` = fragmentos combinados (UML 2). A numeração das mensagens é automática.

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
    C->>SMS: enviarCodigo(celular: String, codigo: String): void
    C-->>-T: código enviado
    T-->>A: exibirMensagem("Informe o código recebido por SMS")

    A->>T: informarCodigo(codigo)
    T->>+C: validarCodigo(codigo: String): ResultadoValidacao
    C->>+S: validarCodigo(codigo: String): ResultadoValidacao
    S->>+CC: validar(codigo: String): ResultadoValidacao
    CC-->>-S: resultado
    S-->>-C: resultado
    C-->>-T: resultado
    alt resultado == VALIDO
        T-->>A: avança para a escolha do plano (DS2)
    else FA1 - resultado == INVALIDO (menos de 3 tentativas)
        T-->>A: exibirMensagem("Código inválido. Tente novamente")
    else FA1 - resultado == BLOQUEADO (3 tentativas inválidas)
        T-->>A: exibirMensagem("Limite de tentativas atingido. Solicite um novo código")
        A->>T: solicitarNovoCodigo()
        T->>+C: reenviarCodigo(): void
        C->>+S: gerarCodigoConfirmacao(): CodigoConfirmacao
        S->>CC: «create» CodigoConfirmacao()
        S-->>-C: novoCod
        C->>SMS: enviarCodigo(celular: String, codigo: String): void
        C-->>-T: código reenviado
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

    T->>+C: listarPlanos(): List<PlanoAssinatura>
    C->>+PLS: listarPlanosAtivos(): List<PlanoAssinatura>
    loop para cada p em planos
        PLS->>PL: isAtivo(): boolean
    end
    PLS-->>-C: planos
    C-->>-T: planos
    T-->>A: exibirPlanos(planos) [quantidade, periodicidade e valor]

    A->>T: selecionarPlano(idPlano)
    A->>T: confirmarPlano()
    T->>+C: selecionarPlano(idPlano: int): void
    C->>+PLS: buscarPlano(idPlano: int): PlanoAssinatura
    PLS-->>-C: p
    C->>+S: contratarPlano(p: PlanoAssinatura): Assinatura
    S->>AT: «create» Assinatura(a: Assinante, p: PlanoAssinatura)
    AT->>PE: «create» Pedido()
    S-->>-C: as
    C-->>-T: plano confirmado
    T-->>A: exibirPreferencias() [solicita as preferências]

    A->>T: informarPreferencias(preferencias)
    T->>+C: registrarPreferencias(nomes: List<String>): void
    loop para cada nome em nomes
        C->>+S: adicionarPreferencia(nome: String): void
        S->>PA: «create» PreferenciaAlimentar(nome: String)
        deactivate S
    end
    C-->>-T: preferências registradas
    T-->>A: avança para a seleção de pratos (DS3)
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
        participant IP as :ItemPrato
    end

    T->>+C: listarPratos(): List<PratoPrincipal>
    C->>+S: getPreferencias(): List<PreferenciaAlimentar>
    S-->>-C: prefs
    C->>+CD: listarPratosDisponiveis(prefs: List<PreferenciaAlimentar>): List<PratoPrincipal>
    loop para cada prato em itens
        CD->>PP: isDisponivel(): boolean
        CD->>PP: atendePreferencias(prefs: List<PreferenciaAlimentar>): boolean
    end
    CD-->>-C: pratos
    C-->>-T: pratos
    T-->>A: exibirPratos(pratos)

    loop enquanto o Assinante seleciona pratos
        A->>T: selecionarPrato(idItem, quantidade)
        T->>+C: adicionarPrato(idItem: int, quantidade: int): boolean
        C->>+CD: buscarItem(idItem: int): ItemCardapio
        CD-->>-C: prato
        C->>+AT: adicionarPrato(prato: PratoPrincipal, quantidade: int): boolean
        AT->>+PL: getQuantidadeRefeicoes(): int
        PL-->>-AT: limite
        AT->>+PE: adicionarPrato(prato: PratoPrincipal, quantidade: int, limite: int): boolean
        PE->>PE: totalPratos(): int
        alt totalPratos + quantidade <= limite
            PE->>IP: «create» ItemPrato(prato: PratoPrincipal, quantidade: int)
            PE-->>AT: true
        else FA2 - quantidade superior à permitida pelo plano
            PE-->>AT: false
        end
        deactivate PE
        AT-->>-C: adicionado
        C-->>-T: adicionado
        alt adicionado
            T-->>A: atualizarContador(totalSelecionado, limite)
        else FA2
            T-->>A: exibirMensagem("Seu plano permite até 'limite' refeições. Ajuste a seleção")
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
        participant IA as :ItemAcompanhamento
        participant IS as :ItemSobremesa
    end

    T->>+C: listarAcompanhamentos(): List<Acompanhamento>
    C->>+CD: listarAcompanhamentos(): List<Acompanhamento>
    CD-->>-C: acompanhamentos
    C-->>-T: acompanhamentos
    T-->>A: exibirAcompanhamentos(acompanhamentos)

    loop enquanto o Assinante seleciona acompanhamentos
        A->>T: selecionarAcompanhamento(idItem, quantidade)
        T->>+C: adicionarAcompanhamento(idItem: int, quantidade: int): void
        C->>+CD: buscarItem(idItem: int): ItemCardapio
        CD-->>-C: acomp
        C->>+AT: adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int): void
        AT->>+PE: adicionarAcompanhamento(acomp: Acompanhamento, quantidade: int): void
        PE->>IA: «create» ItemAcompanhamento(acomp: Acompanhamento, quantidade: int)
        deactivate PE
        deactivate AT
        C-->>-T: adicionado
    end

    T->>+C: listarSobremesas(): List<Sobremesa>
    C->>+CD: listarSobremesas(): List<Sobremesa>
    CD-->>-C: sobremesas
    C-->>-T: sobremesas
    T-->>A: exibirSobremesas(sobremesas)

    loop enquanto o Assinante seleciona sobremesas
        A->>T: selecionarSobremesa(idItem, quantidade)
        T->>+C: adicionarSobremesa(idItem: int, quantidade: int): boolean
        C->>+CD: buscarItem(idItem: int): ItemCardapio
        CD-->>-C: sobremesa
        C->>+AT: adicionarSobremesa(sobremesa: Sobremesa, quantidade: int): boolean
        AT->>+PL: getQuantidadeRefeicoes(): int
        PL-->>-AT: limite
        AT->>+PE: adicionarSobremesa(sobremesa: Sobremesa, quantidade: int, limite: int): boolean
        PE->>PE: totalSobremesas(): int
        alt totalSobremesas + quantidade <= limite
            PE->>IS: «create» ItemSobremesa(sobremesa: Sobremesa, quantidade: int)
            PE-->>AT: true
        else FA2 - quantidade superior à permitida pelo plano
            PE-->>AT: false
        end
        deactivate PE
        AT-->>-C: adicionado
        C-->>-T: adicionado
        opt FA2 - não adicionado
            T-->>A: exibirMensagem("Seu plano permite até 'limite' sobremesas. Ajuste a seleção")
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
        IT->>IC: getNome(): String
        IT-->>-PE: descricao
    end
    PE-->>-AT: resumo
    AT-->>-C: resumo
    C-->>-T: resumo
    T-->>A: exibirResumo(resumo)
    T-->>A: solicitarEndereco()

    A->>T: informarEndereco(cep, logradouro, numero, complemento, bairro, cidade)
    A->>T: confirmarEndereco()
    T->>+C: registrarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String): double
    C->>+S: adicionarEndereco(cep: String, logradouro: String, numero: String, complemento: String, bairro: String, cidade: String): EnderecoEntrega
    S->>EN: «create» EnderecoEntrega(cep, logradouro, numero, complemento, bairro, cidade)
    S-->>-C: end
    C->>+AT: aguardarPagamento(): void
    AT->>AT: alterarStatus(AGUARDANDO_PAGAMENTO)
    deactivate AT
    C->>+AT: calcularValorTotal(): double
    AT->>+PL: getValorMensal(): double
    PL-->>-AT: valor
    AT->>PE: definirValorTotal(valor: double): void
    AT-->>-C: valorTotal
    C-->>-T: valorTotal
    T-->>A: exibirValorTotal(valorTotal) e solicitar dados do cartão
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
        participant PG as pag:Pagamento
        participant PE as ped:Pedido
        participant E as :Entrega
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
    AT-->>-C: pag
    C->>+IO: solicitarAutorizacao(cartao: CartaoCredito, cvv: String, valor: double): String
    IO->>OP: autorizarPagamento(numero, validade, cvv, valor)
    OP-->>IO: codigoAutorizacao ou recusa
    IO-->>-C: codigoAutorizacao

    alt codigoAutorizacao != null (pagamento autorizado)
        C->>PG: confirmar(codigoAutorizacao: String): void
        C->>+AT: ativar(end: EnderecoEntrega): String
        AT->>AT: alterarStatus(ATIVA)
        AT->>+PE: aprovar(end: EnderecoEntrega): void
        PE->>E: «create» Entrega(end: EnderecoEntrega)
        deactivate PE
        AT->>AT: gerarProtocolo(): String
        AT-->>-C: protocolo
        C-->>T: true
        T->>C: obterConfirmacao(): String
        C->>+AT: gerarConfirmacao(): String
        AT->>PE: gerarResumo(): String
        AT->>E: getDataPrevista(): LocalDate
        AT-->>-C: confirmacao
        C-->>T: confirmacao
        T-->>A: exibirConfirmacao(confirmacao) [plano, refeições, periodicidade, endereço, 1ª entrega, protocolo]
    else FA3 - pagamento não autorizado
        C->>PG: recusar(): void
        C-->>T: false
        T-->>A: exibirMensagem("Pagamento não aprovado. Informe outro cartão ou tente novamente")
        Note over AT: assinatura permanece AGUARDANDO_PAGAMENTO
        alt Assinante tenta novamente
            A->>T: informarDadosCartao(...) - retorna ao passo 25
        else Assinante desiste
            A->>T: cancelarAssinatura()
            T->>C: cancelarAssinatura(): void
            C->>+AT: cancelar(): void
            AT->>AT: alterarStatus(CANCELADA)
            AT->>PE: cancelar(): void
            deactivate AT
            T-->>A: exibirMensagem("Assinatura encerrada sem ativação do plano")
        end
    end
    deactivate C
```

---

## 5. Diagrama de classes de projeto

Classes, atributos, métodos e relacionamentos obtidos a partir dos seis diagramas de sequência. Atributos que guardam referência para outro objeto não foram repetidos dentro das classes porque já aparecem como associações.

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
        +exibirPlanos(planos: List~PlanoAssinatura~) void
        +exibirPreferencias() void
        +exibirPratos(pratos: List~PratoPrincipal~) void
        +exibirAcompanhamentos(lista: List~Acompanhamento~) void
        +exibirSobremesas(lista: List~Sobremesa~) void
        +atualizarContador(total: int, limite: int) void
        +exibirResumo(resumo: String) void
        +solicitarEndereco() void
        +exibirValorTotal(valor: double) void
        +exibirConfirmacao(confirmacao: String) void
        +exibirMensagem(mensagem: String) void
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
        +buscarItem(idItem: int) ItemCardapio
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
        +aguardarPagamento() void
        +calcularValorTotal() double
        +registrarPagamento(cartao: CartaoCredito) Pagamento
        +ativar(end: EnderecoEntrega) String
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
    }

    class Entrega {
        <<entity>>
        -idEntrega: int
        -dataPrevista: LocalDate
        -dataRealizada: LocalDate
        -status: String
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
    ControladorAssinatura "1" --> "0..1" EnderecoEntrega : enderecoAtual
    ControladorAssinatura "1" --> "0..1" Pagamento : pagamentoAtual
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
    Assinatura "1" --> "1..*" Pedido : gera
    Assinatura "1" --> "0..*" Pagamento : registra
    Pagamento "0..*" --> "1" CartaoCredito : utiliza
    Pedido "1" *-- "1..*" ItemPrato : contém
    Pedido "1" *-- "0..*" ItemAcompanhamento : contém
    Pedido "1" *-- "0..*" ItemSobremesa : contém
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

## 6. Classes de projeto novas

Classes que não existiam no modelo de domínio e surgiram ao distribuir as responsabilidades nos diagramas de sequência:

| Classe | Estereótipo | Por que surgiu |
|---|---|---|
| `TelaAssinatura` | «boundary» | Objeto de fronteira do ator Assinante, representa as telas do protótipo. |
| `InterfaceOperadoraCartao` | «boundary» | Objeto de fronteira do ator secundário. Substitui a classe `OperadoraCartao` do domínio, já que a operadora é externa ao sistema. |
| `InterfaceSMS` | «boundary» | Encapsula o envio do SMS (no domínio o SMS era só o meio de envio do código). |
| `ControladorAssinatura` | «control» | Controlador do caso de uso: recebe os estímulos da tela e coordena as entidades. Guarda o assinante, a assinatura, o endereço e o pagamento do processo em andamento. |
| `Assinantes` | «collection» | Necessária para buscar o assinante pelo celular e guardar novos assinantes. |
| `PlanosAssinatura` | «collection» | Necessária para listar os planos ativos e buscar o plano escolhido. |
| `ItemPedido` | abstrata | Superclasse de `ItemPrato`, `ItemAcompanhamento` e `ItemSobremesa`, para o `Pedido` montar o resumo percorrendo todos os itens com `getDescricao()`. |
| `ResultadoValidacao` | «enumeration» | Resultado da validação do código (VALIDO, INVALIDO, BLOQUEADO), usado para tratar o FA1. |

## 7. Mapeamento das mensagens para os métodos das classes

Regra usada: toda mensagem recebida por um objeto vira um método da classe desse objeto.

| Mensagem no diagrama de sequência | DS | Classe que recebe (método) |
|---|---|---|
| `informarCelular`, `informarCodigo`, `solicitarNovoCodigo`, `selecionarPlano`, `confirmarPlano`, `informarPreferencias`, `selecionarPrato`, `selecionarAcompanhamento`, `selecionarSobremesa`, `confirmarSelecao`, `informarEndereco`, `confirmarEndereco`, `informarDadosCartao`, `confirmarPagamento`, `cancelarAssinatura` | 1 a 6 | `TelaAssinatura` |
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
| `listarPratosDisponiveis(prefs)`, `listarAcompanhamentos()`, `listarSobremesas()`, `buscarItem(idItem)` | 3, 4 | `Cardapio` |
| `Assinante(celular)`, `gerarCodigoConfirmacao()`, `validarCodigo(codigo)` | 1 | `Assinante` |
| `contratarPlano(p)`, `adicionarPreferencia(nome)`, `getPreferencias()` | 2, 3 | `Assinante` |
| `adicionarEndereco(...)`, `cadastrarCartao(...)` | 5, 6 | `Assinante` |
| `CodigoConfirmacao()`, `validar(codigo)` | 1 | `CodigoConfirmacao` |
| `PreferenciaAlimentar(nome)` | 2 | `PreferenciaAlimentar` |
| `isAtivo()`, `getQuantidadeRefeicoes()`, `getValorMensal()` | 2 a 5 | `PlanoAssinatura` |
| `Assinatura(a, p)`, `adicionarPrato`, `adicionarAcompanhamento`, `adicionarSobremesa` | 2 a 4 | `Assinatura` |
| `gerarResumoPedido()`, `aguardarPagamento()`, `alterarStatus(status)`, `calcularValorTotal()` | 5 | `Assinatura` |
| `registrarPagamento(cartao)`, `ativar(end)`, `gerarProtocolo()`, `gerarConfirmacao()`, `cancelar()` | 6 | `Assinatura` |
| `Pedido()`, `adicionarPrato(..., limite)`, `totalPratos()`, `adicionarAcompanhamento(...)`, `adicionarSobremesa(..., limite)`, `totalSobremesas()` | 2 a 4 | `Pedido` |
| `gerarResumo()`, `definirValorTotal(valor)`, `aprovar(end)`, `cancelar()` | 5, 6 | `Pedido` |
| `ItemPrato(...)`, `ItemAcompanhamento(...)`, `ItemSobremesa(...)`, `getDescricao()` | 3 a 5 | subclasses de `ItemPedido` |
| `isDisponivel()`, `atendePreferencias(prefs)` | 3 | `ItemCardapio` / `PratoPrincipal` |
| `getNome()` | 5 | `ItemCardapio` |
| `EnderecoEntrega(...)` | 5 | `EnderecoEntrega` |
| `CartaoCredito(...)` | 6 | `CartaoCredito` |
| `Pagamento(valor, cartao)`, `confirmar(codigoAutorizacao)`, `recusar()` | 6 | `Pagamento` |
| `Entrega(end)`, `getDataPrevista()` | 6 | `Entrega` |

## 8. Relacionamentos derivados dos diagramas de sequência

| Relacionamento | Tipo | De onde vem |
|---|---|---|
| `TelaAssinatura` → `ControladorAssinatura` | Associação navegável | A tela envia todos os estímulos ao controlador. |
| `ControladorAssinatura` → `Assinantes`, `PlanosAssinatura`, `Cardapio`, `InterfaceSMS`, `InterfaceOperadoraCartao` | Associação navegável | O controlador envia mensagens a esses objetos durante todo o caso de uso. |
| `ControladorAssinatura` → `Assinante`, `Assinatura`, `EnderecoEntrega`, `Pagamento` (0..1) | Associação navegável | O controlador guarda os objetos do processo em andamento entre um estímulo e outro. |
| `Assinantes` ◇ `Assinante`, `PlanosAssinatura` ◇ `PlanoAssinatura`, `Cardapio` ◇ `ItemCardapio` | Agregação | As coleções guardam os objetos, mas eles existem independentemente da coleção. |
| `Assinante` → `CodigoConfirmacao`, `PreferenciaAlimentar`, `Assinatura`, `EnderecoEntrega`, `CartaoCredito` | Associação navegável | O `Assinante` cria esses objetos («create») e os mantém. |
| `Assinatura` → `PlanoAssinatura` | Associação navegável | A assinatura consulta o limite de refeições e o valor do plano. |
| `Assinatura` → `Pedido` e `Assinatura` → `Pagamento` | Associação navegável | A assinatura cria o pedido e o pagamento e repassa mensagens a eles. |
| `Pedido` ◆ `ItemPrato`, `ItemAcompanhamento`, `ItemSobremesa` | Composição | O pedido cria os itens e eles não existem fora do pedido. |
| `Pedido` → `Entrega`, `Entrega` → `EnderecoEntrega` | Associação navegável | Ao ser aprovado, o pedido cria a entrega no endereço informado. |
| `Pagamento` → `CartaoCredito` | Associação navegável | O pagamento é criado com o cartão informado. |
| `ItemPrato` → `PratoPrincipal` (e equivalentes) | Associação navegável | O item usa o item do cardápio para montar a descrição (`getNome()`). |
| `PratoPrincipal` → `PreferenciaAlimentar` | Associação navegável | Usada em `atendePreferencias(prefs)` para filtrar os pratos. |
| `ItemPedido` ◁ itens e `ItemCardapio` ◁ prato, acompanhamento e sobremesa | Generalização | Herança de `getDescricao()` e dos atributos comuns. |
| `InterfaceOperadoraCartao` ⇢ `CartaoCredito` | Dependência | O cartão só é recebido como parâmetro em `solicitarAutorizacao`. |

## 9. Refinamentos em relação ao modelo de domínio

- `StatusAssinatura` ganhou o valor `AGUARDANDO_PAGAMENTO`, exigido pelos passos 23 e FA3.3 do cenário.
- `OperadoraCartao` passou a ser tratada pela fronteira `InterfaceOperadoraCartao`, já que é um ator externo.
- O CVV é enviado apenas para a operadora em `solicitarAutorizacao` e não é armazenado em `CartaoCredito`.
- Foi criada a superclasse abstrata `ItemPedido` para os itens do pedido.
- O limite do plano (FA2) é verificado para pratos principais e sobremesas, como no protótipo (20 refeições e 20 sobremesas no Plano Equilíbrio). Os acompanhamentos não têm limite.