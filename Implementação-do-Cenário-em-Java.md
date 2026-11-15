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

1. [Vídeo de apresentação](#1-vídeo-de-apresentação)
2. [Código-fonte e execução](#2-código-fonte-e-execução)
3. [Cenário implementado](#3-cenário-implementado)
4. [Diagramas UML usados na implementação](#4-diagramas-uml-usados-na-implementação)
5. [Organização do código e estereótipos](#5-organização-do-código-e-estereótipos)
6. [Correspondência entre o diagrama de sequência e o código](#6-correspondência-entre-o-diagrama-de-sequência-e-o-código)
7. [Fluxos alternativos no código](#7-fluxos-alternativos-no-código)
8. [Persistência dos dados](#8-persistência-dos-dados)
9. [Acréscimos em relação à UML](#9-acréscimos-em-relação-à-uml)

---

## 1. Vídeo de apresentação

O vídeo explica o código-fonte por meio dos diagramas UML da Entrega 3, mostrando a relação entre cada parte do diagrama de sequência, a classe e o método Java correspondentes, e o sistema funcionando no fluxo principal e nos fluxos alternativos FA1, FA2 e FA3 do caso de uso.

**Link do vídeo:** https://youtu.be/gKlTCtAeUPw

[![Vídeo da Entrega 4 – Minha Refeição](https://img.youtube.com/vi/gKlTCtAeUPw/hqdefault.jpg)](https://youtu.be/gKlTCtAeUPw)

*Clique na imagem para abrir o vídeo no YouTube.*

O vídeo segue sempre a mesma ordem em cada etapa do cenário: primeiro o trecho do **diagrama de sequência**, depois o **código** que realiza aquele trecho e, por fim, o **programa rodando**.

| Bloco do vídeo | Passos do cenário | O que é mostrado |
|---|---|---|
| Abertura | – | Diagrama de classes de projeto e a organização dos pacotes `fronteira`, `controle`, `colecao`, `entidade` e `persistencia` |
| Validar celular | 1 a 4 e FA1 | `iniciarAssinatura`, geração do código, envio pela `InterfaceSMS` simulada e bloqueio após 3 códigos inválidos |
| Plano e preferências | 5 a 9 | Escolha do Plano Equilíbrio e registro das preferências alimentares |
| Pratos, acompanhamentos e sobremesas | 10 a 18 e FA2 | Filtro de pratos pelas preferências e limite do plano verificado pelo `Pedido` |
| Composição do pedido e endereço | 19 a 24 | Resumo do pedido, endereço de entrega e status Aguardando Pagamento |
| Pagamento e confirmação | 25 a 32 e FA3 | Cartão recusado, nova tentativa com cartão aprovado, ativação da assinatura e desistência (FA3.6) |
| Persistência | – | Arquivos `assinantes.csv` e `assinaturas.csv` gravados na pasta `dados/` |

---

## 2. Código-fonte e execução

**Repositório:** https://github.com/biasnobrega/ProjetoDeSoftware  
**Versão apresentada no vídeo:** commit [`7d780fb`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632)  
**Instruções completas de execução:** [README do repositório](https://github.com/biasnobrega/ProjetoDeSoftware#readme)

O projeto é Java puro (JDK 17 ou superior), com interface gráfica em Swing e sem bibliotecas externas, Maven ou Gradle. Resumo da execução, sempre a partir da raiz do repositório:

| Ambiente | Comandos |
|---|---|
| Linux, macOS ou Git Bash | `./compilar.sh` e depois `./executar.sh` |
| Windows (cmd) | `compilar.bat` e depois `executar.bat` |
| GitHub Codespaces | Abrir a porta **6080** (senha `vscode`) e rodar `./compilar.sh && DISPLAY=:1 ./executar.sh` |
| Compilação manual | `javac -encoding UTF-8 -d out $(find src -name "*.java")` e `java -cp out minharefeicao.Main` |

Dados de teste usados no vídeo:

| Campo | Valor |
|---|---|
| Celular | `(11) 98888-7777` |
| Plano | Equilíbrio (20 refeições) |
| Endereço | CEP `01310-100`, Av. Paulista, 1000, Bela Vista, São Paulo |
| Cartão aprovado | `4111 1111 1111 1111`, validade `12/30`, CVV `123` |
| Cartão recusado (FA3) | `4111 1111 1111 0000` (cartões terminados em `0000` são recusados pela operadora simulada) |

---

## 3. Cenário implementado

**Caso de uso:** Assinar Plano de Refeições · **Ator principal:** Assinante · **Ator secundário:** Operadora de Cartão de Crédito

**Pré-condição:** planos de assinatura disponíveis e cardápio atualizado (lidos de `dados/planos.csv` e `dados/cardapio.csv` na inicialização).  
**Pós-condição:** dados do assinante validados e armazenados, plano selecionado, preferências registradas, refeições selecionadas, endereço de entrega armazenado e pagamento confirmado (assinatura gravada em `dados/assinaturas.csv`).

A implementação realiza o **mesmo cenário** do diagrama de sequência da Entrega 3: o fluxo principal (passos 1 a 32) e os fluxos alternativos FA1 (código de confirmação inválido), FA2 (quantidade de refeições incompatível com o plano) e FA3 (pagamento não autorizado). As telas seguem a ordem do protótipo da Entrega 1.

| Etapa | Passos do cenário | Telas do programa | Fluxo alternativo |
|---|---|---|---|
| Validar celular | 1 a 4 | Criação da conta, Validação por SMS | FA1 |
| Plano e preferências alimentares | 5 a 9 | Escolha do plano, Preferências alimentares | – |
| Pratos principais | 10 a 12 | Seleção de refeições | FA2 |
| Acompanhamentos | 13 a 15 | Seleção de acompanhamentos | – |
| Sobremesas | 16 a 18 | Seleção de sobremesas | FA2 |
| Composição do pedido | 19 e 20 | Resumo do pedido | – |
| Endereço de entrega | 21 a 24 | Endereço de entrega | – |
| Pagamento e confirmação | 25 a 32 | Pagamento, Assinatura confirmada | FA3 |

---

## 4. Diagramas UML usados na implementação

Os diagramas abaixo são os da Entrega 3 (versão definitiva), sem alterações. O código foi escrito a partir deles: cada classe, atributo, método e parâmetro do diagrama de classes de projeto tem o mesmo nome no Java, e cada mensagem do diagrama de sequência é uma chamada dentro do método do objeto de onde a seta sai. A explicação completa dos diagramas está na página [Diagrama de Sequencia e Diagrama de Classes de Projeto](Diagrama-de-Sequencia-e-Diagrama-de-Classes-de-Projeto).

### 4.1 Diagrama de sequência

<img width="5984" height="8174" alt="DiagramaSequencia" src="https://github.com/user-attachments/assets/b8da0f6e-3c5a-4582-a060-7f40d3f42415" />

*Clique na imagem para abrir em tamanho original.*

### 4.2 Diagrama de classes de projeto

<img width="3984" height="3237" alt="DiagramaClassesProjeto" src="https://github.com/user-attachments/assets/ab01c2fc-fa1d-4a50-a2fc-0ec5053d18a8" />

*Clique na imagem para abrir em tamanho original.*

---

## 5. Organização do código e estereótipos

Cada estereótipo do diagrama de classes de projeto virou um pacote Java. O único pacote que não aparece na UML é o `persistencia`, que lê e grava os arquivos CSV (meio de persistência exigido no enunciado).

| Pacote | Classes | Estereótipo no diagrama |
|---|---|---|
| [`minharefeicao.fronteira`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira) | `TelaAssinatura`, `InterfaceSMS`, `InterfaceOperadoraCartao` | «boundary» |
| [`minharefeicao.controle`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle) | `ControladorAssinatura` | «control» |
| [`minharefeicao.colecao`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/colecao) | `Assinantes`, `PlanosAssinatura` | «collection» |
| [`minharefeicao.entidade`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade) | `Assinante`, `CodigoConfirmacao`, `PreferenciaAlimentar`, `PlanoAssinatura`, `Assinatura`, `Pedido`, `ItemPedido`, `ItemPrato`, `ItemAcompanhamento`, `ItemSobremesa`, `Cardapio`, `ItemCardapio`, `PratoPrincipal`, `Acompanhamento`, `Sobremesa`, `EnderecoEntrega`, `Entrega`, `CartaoCredito`, `Pagamento` e as enumerações `ResultadoValidacao`, `StatusAssinatura`, `StatusPedido`, `StatusPagamento`, `StatusEntrega` | «entity», classes abstratas e «enumeration» |
| [`minharefeicao.persistencia`](https://github.com/biasnobrega/ProjetoDeSoftware/tree/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/persistencia) | `PlanoDAO`, `CardapioDAO`, `AssinanteDAO` | Acréscimo técnico (fora da UML) |
| [`minharefeicao`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/Main.java) | `Main` | Cria os objetos que o diagrama de sequência mostra como já existentes no início da interação e abre a tela |

Responsabilidades, como no diagrama:

- A **`TelaAssinatura`** tem exatamente os 18 estímulos públicos do Assinante que aparecem no diagrama (`iniciarContratacao`, `informarNumeroCelular`, ..., `desistirDaAssinatura`). As respostas ao Assinante (`exibir...` e `solicitar...`) são métodos privados, porque no diagrama são mensagens da tela para ela mesma. A tela não tem regra de negócio.
- O **`ControladorAssinatura`** tem exatamente os 18 métodos do diagrama. Ele guarda o assinante, a assinatura e o pagamento do processo em andamento e repassa cada estímulo para a entidade que tem a informação.
- As **entidades** fazem o trabalho: o `Pedido` confere o limite do plano (FA2), o `CodigoConfirmacao` conta as tentativas (FA1), a `Assinatura` muda de status e gera o protocolo, e o `Pedido` aprovado cria a `Entrega` com a data prevista.

---

## 6. Correspondência entre o diagrama de sequência e o código

Os links abaixo apontam para a linha exata do método no commit `7d780fb`. No código, os comentários `// Passo N` e `// FA...` marcam os pontos que correspondem a cada passo do cenário.

| Passos | Estímulo na `TelaAssinatura` | Método no `ControladorAssinatura` | Mensagens enviadas pelo controlador (como no diagrama) |
|---|---|---|---|
| – | [`iniciarContratacao()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L140) | – | A tela solicita o número de celular (`solicitarNumeroCelular`) |
| 1 e 2 | [`informarNumeroCelular(celular)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L145) | [`iniciarAssinatura(celular)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L54) | `Assinantes.buscarPorCelular`; `opt [a == null]`: `new Assinante(celular)` e `Assinantes.adicionar(a)`; `Assinante.gerarCodigoConfirmacao`; `CodigoConfirmacao.getCodigo`; `InterfaceSMS.enviarCodigo` |
| 3 a 5 | [`informarCodigoConfirmacao(codigo)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L152) | [`validarCodigo(codigo)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L72) e [`listarPlanos()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L87) | `Assinante.validarCodigo` → `CodigoConfirmacao.validar` (devolve `VALIDO`, `INVALIDO` ou `BLOQUEADO`); `PlanosAssinatura.listarPlanosAtivos` |
| FA1.5 | [`solicitarNovoCodigo()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L168) | [`reenviarCodigo()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L78) | `Assinante.gerarCodigoConfirmacao` (novo código); `InterfaceSMS.enviarCodigo` |
| 6 | [`selecionarPlano(idPlano)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L176) | [`consultarPlano(idPlano)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L92) | `PlanosAssinatura.buscarPlano` |
| 6 e 7 | [`confirmarPlano()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L189) | [`contratarPlano(idPlano)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L98) | `PlanosAssinatura.buscarPlano`; [`Assinante.contratarPlano(p)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Assinante.java#L51) → «create» `Assinatura(a, p)` → «create» `Pedido()` |
| 8 a 10 | [`informarPreferenciasAlimentares(preferencias)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L195) | [`registrarPreferencias(nomes)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L105) e [`listarPratosDisponiveis()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L114) | `loop`: `Assinante.adicionarPreferencia(nome)` → «create» `PreferenciaAlimentar`; `Assinante.getPreferencias`; [`Cardapio.listarPratosDisponiveis(prefs)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Cardapio.java#L30) com `isDisponivel` e `atendePreferencias` |
| 11 e 12 | [`selecionarPratoPrincipal(idPrato, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L202) | [`adicionarPrato(idPrato, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L121) | `Cardapio.buscarPrato`; `Assinatura.adicionarPrato` → [`Pedido.adicionarPrato(prato, quantidade, limite)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L31) → «create» `ItemPrato` |
| 13 | [`concluirSelecaoPratos()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L214) | [`listarAcompanhamentos()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L130) | `Cardapio.listarAcompanhamentos` |
| 14 e 15 | [`selecionarAcompanhamento(idAcompanhamento, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L219) | [`adicionarAcompanhamento(idAcompanhamento, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L136) | `Cardapio.buscarAcompanhamento`; `Assinatura.adicionarAcompanhamento` → `Pedido.adicionarAcompanhamento` → «create» `ItemAcompanhamento` (sem limite) |
| 16 | [`concluirSelecaoAcompanhamentos()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L226) | [`listarSobremesas()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L144) | `Cardapio.listarSobremesas` |
| 17 e 18 | [`selecionarSobremesa(idSobremesa, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L231) | [`adicionarSobremesa(idSobremesa, quantidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L150) | `Cardapio.buscarSobremesa`; `Assinatura.adicionarSobremesa` → [`Pedido.adicionarSobremesa(sobremesa, quantidade, limite)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L56) → «create» `ItemSobremesa` |
| 19 | [`concluirSelecaoSobremesas()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L243) | [`obterResumoPedido()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L159) | `Assinatura.gerarResumoPedido` → [`Pedido.gerarResumo`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L76) → `getDescricao()` polimórfico de cada `ItemPedido` |
| 20 | [`confirmarComposicaoPedido()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L248) | – | A tela solicita o endereço de entrega (`solicitarEnderecoEntrega`) |
| 21 | [`informarEnderecoEntrega(cep, logradouro, numero, complemento, bairro, cidade)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L253) | – | A tela apresenta o endereço para conferência (`exibirEnderecoParaConferencia`) |
| 21 a 24 | [`confirmarEnderecoEntrega()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L265) | [`registrarEnderecoEntrega(...)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L165) | `Assinante.adicionarEndereco` → «create» `EnderecoEntrega`; `Assinatura.definirEnderecoEntrega`; `Assinatura.aguardarPagamento` (status `AGUARDANDO_PAGAMENTO`); `Assinatura.calcularValorTotal` → `Pedido.definirValorTotal` |
| 25 a 28 | [`confirmarPagamento(nomeTitular, numeroCartao, validade, cvv)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L272) | [`efetuarPagamento(...)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L180) | `Assinante.cadastrarCartao` → «create» `CartaoCredito`; [`Assinatura.registrarPagamento`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Assinatura.java#L76) → «create» `Pagamento`; [`InterfaceOperadoraCartao.solicitarAutorizacao(cartao, cvv, valor)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/InterfaceOperadoraCartao.java#L13); `alt` autorizado: `Pagamento.confirmar` |
| 29 e 30 | (continuação de `confirmarPagamento`) | (continuação de `efetuarPagamento`) | [`Assinatura.ativar()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Assinatura.java#L83) → [`Pedido.aprovar(end)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L89) → «create» [`Entrega(end)`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Entrega.java#L19) → `calcularDataPrevista`; `gerarProtocolo` |
| 31 e 32 | (continuação de `confirmarPagamento`) | [`obterConfirmacao()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L206) | [`Assinatura.gerarConfirmacao()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Assinatura.java#L96) com plano, pedido, endereço e `Pedido.getDataPrevistaEntrega` |
| FA3.6 | [`desistirDaAssinatura()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/TelaAssinatura.java#L287) | [`cancelarAssinatura()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/controle/ControladorAssinatura.java#L212) | [`Assinatura.cancelar()`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Assinatura.java#L107) → `Pedido.cancelar` |

Exemplo de correspondência direta (passos 1 e 2): no diagrama, o controlador envia `buscarPorCelular` para `:Assinantes`; dentro do fragmento `opt [a == null]` cria o `Assinante` e o adiciona à coleção; depois o assinante gera o `CodigoConfirmacao` e o controlador o envia pela `:InterfaceSMS`. No código, o método `iniciarAssinatura` faz exatamente essas chamadas, na mesma ordem:

```java
public void iniciarAssinatura(String celular) {
    // Passo 1: busca o assinante pelo celular
    Assinante a = assinantes.buscarPorCelular(celular);
    if (a == null) {
        // opt [a == null]: assinante novo (se já existe no CSV, é reaproveitado)
        a = new Assinante(celular);
        assinantes.adicionar(a);
    }
    this.assinanteAtual = a;
    this.assinaturaAtual = null;
    this.pagamentoAtual = null;

    // Passo 2: gera o código e envia por SMS
    CodigoConfirmacao cod = a.gerarCodigoConfirmacao();
    String codigo = cod.getCodigo();
    interfaceSMS.enviarCodigo(celular, codigo);
}
```

---

## 7. Fluxos alternativos no código

| Fluxo | Onde é decidido | Como aparece no programa | Como testar |
|---|---|---|---|
| **FA1** – código de confirmação inválido | [`CodigoConfirmacao.validar`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/CodigoConfirmacao.java#L29) conta uma tentativa a cada código errado ou expirado (10 min) e, na 3ª falha, devolve `BLOQUEADO` | A tela mostra "Código inválido. Tente novamente"; após 3 erros bloqueia o botão "Validar código" até o assinante pedir um novo código (`solicitarNovoCodigo`) | Digitar 3 códigos errados, clicar em "Reenviar código" e digitar o novo código |
| **FA2** – quantidade incompatível com o plano | [`Pedido.adicionarPrato`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L31) e [`Pedido.adicionarSobremesa`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/entidade/Pedido.java#L56) conferem `total + quantidade <= limite` (limite = `getQuantidadeRefeicoes()` do plano) e devolvem `false` quando passa | A tela mostra "Seu plano permite até 20 refeições. Ajuste a seleção" e a seleção continua; acompanhamentos não têm limite, como na Entrega 3 | No Plano Equilíbrio, adicionar 15 de um prato e depois 10 de outro |
| **FA3** – pagamento não autorizado | [`InterfaceOperadoraCartao.solicitarAutorizacao`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/fronteira/InterfaceOperadoraCartao.java#L13) devolve `null` (operadora simulada recusa cartões terminados em `0000`); o controlador chama `Pagamento.recusar()` e a assinatura continua `AGUARDANDO_PAGAMENTO` | A tela mostra "Pagamento não aprovado. Informe outro cartão ou tente novamente" e libera o botão "Desistir da assinatura" | Pagar com `4111 1111 1111 0000`; depois tentar de novo com `4111 1111 1111 1111` (FA3.4) ou clicar em "Desistir da assinatura" (FA3.6, assinatura gravada como `CANCELADA`) |

---

## 8. Persistência dos dados

A persistência usa arquivos **CSV** na pasta `dados/` (separador `;`, codificação UTF-8, primeira linha com o cabeçalho), lidos e gravados pelas classes do pacote `persistencia` (padrão DAO, Bezerra 12.2.3), para que as entidades do domínio não dependam do formato do arquivo.

| Arquivo | Classe | Conteúdo | Quando é usado |
|---|---|---|---|
| `planos.csv` | [`PlanoDAO`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/persistencia/PlanoDAO.java) | Planos de assinatura (id, nome, quantidade de refeições, periodicidade, valor mensal, ativo) | Lido na inicialização (pré-condição: planos disponíveis) |
| `cardapio.csv` | [`CardapioDAO`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/persistencia/CardapioDAO.java) | Pratos, acompanhamentos e sobremesas, com disponibilidade e preferências compatíveis | Lido na inicialização (pré-condição: cardápio atualizado) |
| `assinantes.csv` | [`AssinanteDAO`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/persistencia/AssinanteDAO.java) | Assinantes cadastrados (id, nome, celular) | Lido na inicialização; gravado em `Assinantes.adicionar(a)` (passo 1) |
| `assinaturas.csv` | [`AssinanteDAO`](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/src/minharefeicao/persistencia/AssinanteDAO.java) | Protocolo, plano, status, valor, endereço, final do cartão, status do pagamento, data prevista e itens do pedido | Gravado quando a assinatura é ativada (passo 30) ou cancelada (FA3.6) |

Por segurança, o CVV nunca é gravado e do número do cartão só se grava o final.

---

## 9. Acréscimos em relação à UML

Nenhuma classe, método ou relacionamento do diagrama da Entrega 3 foi renomeado ou removido, e todas as assinaturas (parâmetros e retornos) são as do diagrama. O que existe no código e não aparece nos diagramas está listado, com o motivo de cada item, no arquivo [ACRESCIMOS-UML.md](https://github.com/biasnobrega/ProjetoDeSoftware/blob/7d780fb02f9c88f082f0e526959455f598229632/ACRESCIMOS-UML.md). Os principais são:

| Acréscimo | Motivo |
|---|---|
| Pacote `persistencia` (`PlanoDAO`, `CardapioDAO`, `AssinanteDAO`) | Persistência em CSV exigida pelo enunciado, isolada do domínio |
| Classe `Main` | Cria os objetos que o diagrama mostra como já existentes no início da interação (fronteiras, controlador, coleções e cardápio) |
| `Assinantes.gravarAssinatura(a, as)`, chamado em `efetuarPagamento` (aprovado) e em `cancelarAssinatura` | Grava a assinatura no `assinaturas.csv`; é a única mensagem acrescentada ao fluxo do diagrama de sequência |
| Construtores com todos os campos e getters usados pelos DAOs | Recriar planos, itens do cardápio e assinantes lidos dos arquivos e gravar as assinaturas |
| `InterfaceSMS` e `InterfaceOperadoraCartao` simuladas | Não há serviço real de SMS nem operadora: o código aparece numa janela e cartões terminados em `0000` são recusados |
| Máscaras e validação de formato na `TelaAssinatura` | Celular, CEP, cartão, validade e CVV já se formatam e não aceitam dígitos a mais; não há regra de negócio na tela |
