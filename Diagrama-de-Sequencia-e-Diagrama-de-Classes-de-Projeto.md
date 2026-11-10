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
5. [Diagrama de sequência](#5-diagrama-de-sequência)
6. [Diagrama de classes de projeto](#6-diagrama-de-classes-de-projeto)
7. [Classes de projeto novas](#7-classes-de-projeto-novas)
8. [Mapeamento das mensagens para os métodos das classes](#8-mapeamento-das-mensagens-para-os-métodos-das-classes)
9. [Relacionamentos derivados do diagrama de sequência](#9-relacionamentos-derivados-do-diagrama-de-sequência)
10. [Refinamentos em relação ao modelo de domínio](#10-refinamentos-em-relação-ao-modelo-de-domínio)
11. [Histórico de revisões](#11-histórico-de-revisões)

---

## 1. Cenário de caso de uso

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

**Pré-condição:** planos de assinatura disponíveis e cardápio atualizado.  
**Pós-condição:** dados do assinante validados e armazenados, plano selecionado, preferências registradas, refeições selecionadas, endereço de entrega armazenado e pagamento confirmado.

O cenário é realizado por **um único diagrama de sequência** (seção 5), que cobre o fluxo principal (passos 1 a 32) e os fluxos alternativos FA1 (código de confirmação inválido), FA2 (quantidade de refeições incompatível com o plano) e FA3 (pagamento não autorizado). Para facilitar a leitura, o diagrama tem notas que marcam cada etapa, na mesma ordem das telas do protótipo:

| Etapa no diagrama | Passos do cenário | Telas do protótipo | Fluxo alternativo |
|---|---|---|---|
| Validar celular | 1 a 4 | Criação da conta, Validação por SMS | FA1 |
| Plano e preferências alimentares | 5 a 9 | Escolha do plano, Preferências alimentares | – |
| Pratos principais | 10 a 12 | Seleção de refeições | FA2 |
| Acompanhamentos | 13 a 15 | Seleção de acompanhamentos | – |
| Sobremesas | 16 a 18 | Seleção de sobremesas | FA2 |
| Composição do pedido | 19 e 20 | Resumo do pedido | – |
| Endereço de entrega | 21 a 24 | Endereço de entrega | – |
| Pagamento e confirmação | 25 a 32 | Pagamento, Processamento, Assinatura confirmada | FA3 |

## 2. Protótipo de referência

O diagrama de sequência segue a navegação do protótipo da Entrega 1 (caminho feliz com o **Plano Equilíbrio**, 20 refeições e 20 sobremesas).

**Protótipo navegável:** https://www.figma.com/make/hnIdoltg60P1GVM5dfVtzD/Criar-tela-de-conta?fullscreen=1&t=2xNQxom6Gp6rrGO2-1&code-node-id=0-6  
**Página da Entrega 1 na Wiki:** [Protótipo ‐ Minha Refeição](Protótipo-‐-Minha-Refeição)

| Etapa | Telas do protótipo |
|---|---|
| Validar celular (passos 1 a 4) | <img width="160" alt="Criação da conta" src="https://github.com/user-attachments/assets/2ddfa464-01f1-4c1d-8370-1e45fdcbdf16" /> <img width="160" alt="Validação por SMS" src="https://github.com/user-attachments/assets/2f1947e0-b2e5-4dd8-a8d5-5419dd87c758" /> |
| Plano e preferências (passos 5 a 9) | <img width="160" alt="Escolha do plano" src="https://github.com/user-attachments/assets/4d244110-2bfd-4a78-b7d5-deffc03b6d22" /> <img width="160" alt="Preferências alimentares" src="https://github.com/user-attachments/assets/5df8208d-6870-4227-8897-6ff270123f74" /> |
| Pratos, acompanhamentos e sobremesas (passos 10 a 18) | <img width="160" alt="Seleção de pratos" src="https://github.com/user-attachments/assets/2ea966bd-9e01-47ed-aa9f-27effe1ba6cb" /> <img width="160" alt="Seleção de acompanhamentos" src="https://github.com/user-attachments/assets/5ba22dae-187a-45a9-9e4e-27b6121b59bf" /> <img width="160" alt="Seleção de sobremesas" src="https://github.com/user-attachments/assets/97ed9ac4-5745-4017-a952-68547c2ff92e" /> |
| Composição e endereço (passos 19 a 24) | <img width="160" alt="Resumo do pedido" src="https://github.com/user-attachments/assets/adcb5067-6c7b-464a-99d4-d30e5962a953" /> <img width="160" alt="Endereço de entrega" src="https://github.com/user-attachments/assets/f9164d33-58f8-43f3-89f8-b1cd2f92283b" /> |
| Pagamento e confirmação (passos 25 a 32) | <img width="160" alt="Pagamento" src="https://github.com/user-attachments/assets/b6a3b9ae-7a58-4875-a473-1487906b29fa" /> <img width="160" alt="Assinatura confirmada" src="https://github.com/user-attachments/assets/fa298c8b-1adb-41fa-bd20-d5ff52c8b8b6" /> |

## 3. Objetos participantes e distribuição de responsabilidades

Seguindo o roteiro de Bezerra (2015) visto no Tópico 7, foi colocado um objeto de **fronteira** para cada ator (e para o serviço externo de SMS), um **controlador** para o caso de uso e os objetos **entidade** do modelo de domínio. Cada estímulo do ator entra pela fronteira, o controlador o repassa e a mensagem chega à entidade que tem a informação (atributo) ou conhece o objeto (ligação) capaz de respondê-la.

No diagrama, cada objeto traz seu estereótipo («boundary», «control», «collection», «entity»). Os objetos que **já existem no início da interação** ficam no topo, agrupados nas áreas Fronteira, Controle e Entidade. Os objetos que **são criados durante a interação** aparecem na altura da mensagem «create», à direita do diagrama, conforme a notação de criação de objetos de Bezerra (2015, seção 7.2.4).

| Estereótipo | Objeto | Existe no início? | Responsabilidade |
|---|---|---|---|
| «boundary» | `:TelaAssinatura` | Sim | Telas do protótipo. Recebe os estímulos do Assinante e exibe as respostas. Não contém regras de negócio. |
| «boundary» | `:InterfaceSMS` | Sim | Comunicação com o serviço de envio de SMS. |
| «boundary» | `:InterfaceOperadoraCartao` | Sim | Comunicação com o ator Operadora de Cartão de Crédito. |
| «control» | `:ControladorAssinatura` | Sim | Coordena o caso de uso e repassa cada estímulo para a entidade que tem a informação. |
| «collection» | `:Assinantes`, `:PlanosAssinatura` | Sim | Coleções dos assinantes cadastrados (busca por celular) e dos planos disponíveis. |
| «entity» | `p:PlanoAssinatura`, `:Cardapio`, `prato:PratoPrincipal`, `acomp:Acompanhamento`, `sobremesa:Sobremesa` | Sim (pré-condição: planos disponíveis e cardápio atualizado) | Dados do plano e do cardápio consultados no cenário. |
| «entity» | `a:Assinante` (quando é um assinante novo), `cod:CodigoConfirmacao`, `novoCod:CodigoConfirmacao`, `as:Assinatura`, `ped:Pedido`, `pref:PreferenciaAlimentar`, `ip:ItemPrato`, `ia:ItemAcompanhamento`, `is:ItemSobremesa`, `end:EnderecoEntrega`, `cartao:CartaoCredito`, `pag:Pagamento`, `ent:Entrega` | Não, são criados com «create» | Classes do modelo de domínio (Entrega 2), agora com métodos. |

## 4. Estímulos do ator

Estímulos que o **Assinante** gera na `:TelaAssinatura` e que o sistema deve responder. Os nomes descrevem a ação do Assinante na tela, e cada um tem uma resposta do sistema no diagrama:

| # | Estímulo do Assinante | Passo | Botão / ação no protótipo | Resposta do sistema |
|---|---|---|---|---|
| 1 | `iniciarContratacao()` | – | "Começar" e "Criar uma conta" | Solicita o número de celular |
| 2 | `informarNumeroCelular(celular: String)` | 1 | Informar celular e "Continuar" | Gera o código e envia por SMS (passo 2) |
| 3 | `informarCodigoConfirmacao(codigo: String)` | 3 | Digitar o código recebido | Valida o código (passo 4) e apresenta os planos (passo 5), ou trata o FA1 |
| 4 | `solicitarNovoCodigo()` | FA1.5 | "Reenviar código" | Gera e envia um novo código |
| 5 | `selecionarPlano(idPlano: int)` | 6 | Escolher o plano | Apresenta os dados do plano para conferência |
| 6 | `confirmarPlano()` | 6 | "Continuar" / confirmar o plano | Cria a assinatura e o pedido e solicita as preferências (passo 7) |
| 7 | `informarPreferenciasAlimentares(preferencias: List<String>)` | 8 | Marcar as preferências | Armazena as preferências (passo 9) e apresenta os pratos compatíveis (passo 10) |
| 8 | `selecionarPratoPrincipal(idPrato: int, quantidade: int)` | 11 | Escolher prato e quantidade | Adiciona o prato ao pedido (passo 12) ou trata o FA2 |
| 9 | `concluirSelecaoPratos()` | 13 | "Continuar" após os pratos | Apresenta os acompanhamentos (passo 13) |
| 10 | `selecionarAcompanhamento(idAcompanhamento: int, quantidade: int)` | 14 | Escolher acompanhamento | Adiciona o acompanhamento ao pedido (passo 15) |
| 11 | `concluirSelecaoAcompanhamentos()` | 16 | "Continuar" após os acompanhamentos | Apresenta as sobremesas (passo 16) |
| 12 | `selecionarSobremesa(idSobremesa: int, quantidade: int)` | 17 | Escolher sobremesa e quantidade | Adiciona a sobremesa ao pedido (passo 18) ou trata o FA2 |
| 13 | `concluirSelecaoSobremesas()` | 19 | "Continuar" após as sobremesas | Apresenta a composição completa do pedido (passo 19) |
| 14 | `confirmarComposicaoPedido()` | 20 | Confirmar o resumo do pedido | Solicita o endereço de entrega (passo 20) |
| 15 | `informarEnderecoEntrega(cep, logradouro, numero, complemento, bairro, cidade)` | 21 | Preencher o endereço | Apresenta o endereço para conferência |
| 16 | `confirmarEnderecoEntrega()` | 21 | Confirmar o endereço | Armazena o endereço, muda o status para Aguardando Pagamento e apresenta o valor total (passos 22 a 24) |
| 17 | `confirmarPagamento(nomeTitular, numeroCartao, validade, cvv)` | 25 | Preencher o cartão e "Confirmar pagamento" | Solicita autorização, registra o pagamento, ativa a assinatura e apresenta a confirmação (passos 26 a 32), ou trata o FA3 |
| 18 | `desistirDaAssinatura()` | FA3.6 | Desistir após a recusa | Encerra o processo sem ativar o plano |

Estímulo do ator secundário **Operadora de Cartão de Crédito**: resposta a `autorizarPagamento(...)` com o código de autorização ou a recusa (passo 27 / FA3.1).

---

## 5. Diagrama de sequência

> **Convenções:** seta cheia = mensagem síncrona com a assinatura do método; seta tracejada com «create» = criação de objeto, apontando para o retângulo do objeto criado, que aparece na altura da mensagem; demais setas tracejadas = retorno, desenhadas apenas quando o método devolve um valor; `alt`, `opt` e `loop` = fragmentos combinados da UML 2, com a condição de guarda (o Mermaid a exibe entre colchetes). As respostas apresentadas ao Assinante são mensagens da tela para ela mesma (`exibir...` e `solicitar...`), pois são operações da classe `TelaAssinatura`.


<img width="5984" height="8174" alt="DiagramaSequencia" src="https://github.com/user-attachments/assets/b8da0f6e-3c5a-4582-a060-7f40d3f42415" />


*Diagrama construído no Mermaid. Clique na imagem para abrir em tamanho original.*

---

## 6. Diagrama de classes de projeto

Classes, atributos, métodos e relacionamentos obtidos a partir do diagrama de sequência. Atributos que guardam referência para outro objeto não foram repetidos dentro das classes porque já aparecem como associações. Setas contínuas indicam associação navegável; setas tracejadas indicam dependência (o objeto só é recebido como parâmetro ou retorno, ou usado como variável local).


<img width="3984" height="3237" alt="DiagramaClassesProjeto" src="https://github.com/user-attachments/assets/ab01c2fc-fa1d-4a50-a2fc-0ec5053d18a8" />


*Diagrama construído no Mermaid. Clique na imagem para abrir em tamanho original.*

## 7. Classes de projeto novas

Classes que não existiam no modelo de domínio e surgiram ao distribuir as responsabilidades no diagrama de sequência:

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

| Mensagem no diagrama de sequência | Passos | Classe que recebe (método) |
|---|---|---|
| `iniciarContratacao`, `informarNumeroCelular`, `informarCodigoConfirmacao`, `solicitarNovoCodigo`, `selecionarPlano`, `confirmarPlano`, `informarPreferenciasAlimentares`, `selecionarPratoPrincipal`, `concluirSelecaoPratos`, `selecionarAcompanhamento`, `concluirSelecaoAcompanhamentos`, `selecionarSobremesa`, `concluirSelecaoSobremesas`, `confirmarComposicaoPedido`, `informarEnderecoEntrega`, `confirmarEnderecoEntrega`, `confirmarPagamento`, `desistirDaAssinatura` | 1 a 32 | `TelaAssinatura` (públicos, estímulos do ator) |
| `solicitarNumeroCelular`, `exibirMensagem`, `exibirPlanos`, `exibirPlanoSelecionado`, `solicitarPreferencias`, `exibirPratos`, `atualizarContador`, `exibirAcompanhamentos`, `exibirSobremesas`, `exibirResumoPedido`, `solicitarEnderecoEntrega`, `exibirEnderecoParaConferencia`, `exibirValorTotal`, `exibirConfirmacao` | 1 a 32 | `TelaAssinatura` (privados, mensagens para si mesma) |
| `iniciarAssinatura(celular)`, `validarCodigo(codigo)`, `reenviarCodigo()` | 1 a 4 | `ControladorAssinatura` |
| `listarPlanos()`, `consultarPlano(idPlano)`, `contratarPlano(idPlano)`, `registrarPreferencias(nomes)` | 5 a 9 | `ControladorAssinatura` |
| `listarPratosDisponiveis()`, `adicionarPrato(idPrato, quantidade)` | 10 a 12 | `ControladorAssinatura` |
| `listarAcompanhamentos()`, `adicionarAcompanhamento(...)`, `listarSobremesas()`, `adicionarSobremesa(...)` | 13 a 18 | `ControladorAssinatura` |
| `obterResumoPedido()`, `registrarEnderecoEntrega(...)` | 19 a 24 | `ControladorAssinatura` |
| `efetuarPagamento(...)`, `obterConfirmacao()`, `cancelarAssinatura()` | 25 a 32 | `ControladorAssinatura` |
| `enviarCodigo(celular, codigo)` | 2 | `InterfaceSMS` |
| `solicitarAutorizacao(cartao, cvv, valor)` | 26 e 27 | `InterfaceOperadoraCartao` |
| `buscarPorCelular(celular)`, `adicionar(a)` | 1 e 2 | `Assinantes` |
| `listarPlanosAtivos()`, `buscarPlano(idPlano)` | 5 e 6 | `PlanosAssinatura` |
| `listarPratosDisponiveis(prefs)`, `buscarPrato(idPrato)`, `listarAcompanhamentos()`, `buscarAcompanhamento(idAcompanhamento)`, `listarSobremesas()`, `buscarSobremesa(idSobremesa)` | 10 a 18 | `Cardapio` |
| `Assinante(celular)`, `gerarCodigoConfirmacao()`, `validarCodigo(codigo)` | 1 a 4 | `Assinante` |
| `contratarPlano(p)`, `adicionarPreferencia(nome)`, `getPreferencias()` | 6 a 10 | `Assinante` |
| `adicionarEndereco(...)`, `cadastrarCartao(...)` | 22 e 25 | `Assinante` |
| `CodigoConfirmacao()`, `getCodigo()`, `validar(codigo)` | 2 a 4 | `CodigoConfirmacao` |
| `PreferenciaAlimentar(nome)` | 9 | `PreferenciaAlimentar` |
| `isAtivo()`, `getQuantidadeRefeicoes()`, `getValorMensal()`, `getNome()`, `getPeriodicidadeEntrega()` | 5 a 31 | `PlanoAssinatura` |
| `Assinatura(a, p)`, `adicionarPrato`, `adicionarAcompanhamento`, `adicionarSobremesa` | 6 a 18 | `Assinatura` |
| `gerarResumoPedido()`, `definirEnderecoEntrega(end)`, `aguardarPagamento()`, `alterarStatus(status)`, `calcularValorTotal()` | 19 a 24 | `Assinatura` |
| `registrarPagamento(cartao)`, `ativar()`, `gerarProtocolo()`, `gerarConfirmacao()`, `cancelar()` | 25 a 32 | `Assinatura` |
| `Pedido()`, `adicionarPrato(..., limite)`, `totalPratos()`, `adicionarAcompanhamento(...)`, `adicionarSobremesa(..., limite)`, `totalSobremesas()` | 6 a 18 | `Pedido` |
| `gerarResumo()`, `definirValorTotal(valor)`, `aprovar(end)`, `alterarStatus(status)`, `getDataPrevistaEntrega()`, `cancelar()` | 19 a 32 | `Pedido` |
| `ItemPrato(...)`, `ItemAcompanhamento(...)`, `ItemSobremesa(...)`, `getDescricao()` | 12 a 19 | subclasses de `ItemPedido` |
| `isDisponivel()`, `atendePreferencias(prefs)` | 10 | `ItemCardapio` / `PratoPrincipal` |
| `getNome()` | 19 | `ItemCardapio` |
| `EnderecoEntrega(...)`, `getDescricao()` | 22 e 31 | `EnderecoEntrega` |
| `CartaoCredito(...)` | 25 | `CartaoCredito` |
| `Pagamento(valor, cartao)`, `confirmar(codigoAutorizacao)`, `recusar()` | 25 a 28 | `Pagamento` |
| `Entrega(end)`, `calcularDataPrevista()`, `getDataPrevista()` | 29 a 31 | `Entrega` |

## 9. Relacionamentos derivados do diagrama de sequência

| Relacionamento | Tipo | De onde vem |
|---|---|---|
| `TelaAssinatura` → `ControladorAssinatura` | Associação navegável | A tela envia todos os estímulos ao controlador. |
| `ControladorAssinatura` → `Assinantes`, `PlanosAssinatura`, `Cardapio`, `InterfaceSMS`, `InterfaceOperadoraCartao` | Associação navegável | O controlador envia mensagens a esses objetos durante todo o caso de uso. |
| `ControladorAssinatura` → `Assinante`, `Assinatura`, `Pagamento` (0..1) | Associação navegável | O controlador guarda os objetos do processo em andamento entre um estímulo e outro. |
| `ControladorAssinatura` ⇢ `CodigoConfirmacao`, `EnderecoEntrega`, `CartaoCredito`, `PreferenciaAlimentar`, `ItemCardapio` | Dependência | O controlador só recebe esses objetos como retorno e os usa ou repassa na mesma operação (ex.: `getCodigo()`, `adicionarPrato(prato, ...)`, `listarPratosDisponiveis(prefs)`). |
| `TelaAssinatura` ⇢ `PlanoAssinatura`, `ItemCardapio` | Dependência | A tela recebe planos e itens do cardápio como retorno para exibi-los (`exibirPlanos`, `exibirPlanoSelecionado`, `exibirPratos`...). |
| `Assinantes` ◇ `Assinante`, `PlanosAssinatura` ◇ `PlanoAssinatura`, `Cardapio` ◇ `ItemCardapio` | Agregação | As coleções guardam os objetos, mas eles existem independentemente da coleção. |
| `Assinante` → `CodigoConfirmacao`, `PreferenciaAlimentar`, `Assinatura`, `EnderecoEntrega`, `CartaoCredito` | Associação navegável | O `Assinante` cria esses objetos («create») e os mantém. |
| `Assinatura` → `PlanoAssinatura` | Associação navegável | A assinatura consulta o limite de refeições, o valor e os dados do plano. |
| `Assinatura` → `EnderecoEntrega` (0..1) | Associação navegável | A assinatura guarda o endereço informado no passo 22 (`definirEnderecoEntrega`) e o usa ao aprovar o pedido e na confirmação. |
| `Assinatura` → `Pedido` e `Assinatura` → `Pagamento` | Associação navegável | A assinatura cria o pedido e o pagamento e repassa mensagens a eles. |
| `Pedido` ◆ `ItemPedido` (0..*) | Composição | O pedido cria os itens e eles não existem fora do pedido. O pedido começa vazio (EM_MONTAGEM), por isso a multiplicidade mínima é 0. |
| `Pedido` → `Entrega`, `Entrega` → `EnderecoEntrega` | Associação navegável | Ao ser aprovado, o pedido cria a entrega no endereço informado; a assinatura obtém a data prevista pelo pedido (`getDataPrevistaEntrega()`), que a pede à entrega. |
| `Pedido` ⇢ `EnderecoEntrega` | Dependência | O pedido só recebe o endereço como parâmetro em `aprovar(end)` e o repassa ao criar a `Entrega`. |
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
- A data prevista da primeira entrega é obtida pela `Assinatura` por meio do `Pedido` (`getDataPrevistaEntrega()`), já que a `Assinatura` não tem ligação direta com a `Entrega`.

