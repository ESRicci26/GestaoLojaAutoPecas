# GestaoLojaAutoPecas

Sistema web de **Gestão de Lojas de Auto Peças Automotivas**: PDV de balcão com busca por peça e por veículo, pedidos e orçamentos,
estoque com livro-razão, compras, financeiro (contas a pagar/receber e caixa), fiscal simulado (NF-e/NFC-e), garantias, trocas e devoluções,
oficina (ordens de serviço), indicadores e relatórios gerenciais.

- **Pacote base:** `br.com.javaricci`
- **Pasta do projeto:** `GestaoLojaAutoPecas`
- **Banco de dados:** PostgreSQL, database `gestaolojaautopecas`
- **Stack:** Java 21 · Maven · Spring Boot 3.3 · Spring `JdbcTemplate` (sem JPA) · Thymeleaf · HTML/CSS/JS puros (sem frameworks de front)
- **Sem Lombok.** Todo o código, nomes, textos e telas estão em **português**.


---

## 1. Como executar

### Pré-requisitos
Java 21, Maven 3.9+ e PostgreSQL 14+ (ou Docker).

### Passo 1 — criar o banco e as tabelas
```bash
psql -U postgres -f banco/01_criar_banco.sql
psql -U postgres -d gestaolojaautopecas -f banco/02_criar_tabelas.sql
```
Alternativa com Docker (cria banco **e** tabelas): `docker compose up -d`.

### Passo 2 — configurar a conexão (opcional)
Padrão: `localhost:5432`, usuário `postgres`, senha `postgres`. Para mudar, use variáveis de ambiente
`BANCO_URL`, `BANCO_USUARIO`, `BANCO_SENHA` ou edite `src/main/resources/application.properties`.

**Se utilizar o DUMP que está na pasta banco "gestaolojaautopecas.sql" não precisa executar os script acima, exceto a criação do database.**

### Passo 3 — subir a aplicação
```bash
mvn spring-boot:run        # ou ./executar.sh  /  executar.bat
```
Abra <http://localhost:8080>. **Primeiro acesso:** login `admin`, senha `admin123` (troque em *Segurança → Usuários*).

| # | Nome | Login | E-mail | Perfil | Senha |
|---|---|---|---|---|---|
| 1 | Marcos Pereira | marcos | marcos@lojaauto.com.br | Vendedor | Marcos@123 |
| 2 | Ana Souza | ana | ana@lojaauto.com.br | Operador de caixa | Ana@12345 |
| 3 | Carlos Lima | carlos | carlos@lojaauto.com.br | Gerente | Carlos@123 |
| 4 | Juliana Alves | juliana | juliana@lojaauto.com.br | Estoquista | Juliana@123 |
| 5 | Rafael Costa | rafael | rafael@lojaauto.com.br | Mecânico | Rafael@123 |
| 6 | Edilson Salvador Ricci | edilson | esricci26@gmail.com | Administrador | $#@ricci |

### Testes
```bash
mvn test
```
Os testes unitários cobrem as estratégias de pagamento, o Builder de venda e os validadores (não exigem banco).

---

## 2. Funcionalidades (mapeadas da página de referência)

| Área da referência | Implementação neste projeto |
|---|---|
| Catálogo de aplicações e busca por veículo | Montadoras, modelos de veículo e *Aplicações do produto*; o PDV filtra peças por veículo e ano |
| Controle de estoque (entradas, saídas, localização) | Produtos com localização, estoque mínimo, **livro-razão** `movimento_estoque` (saldo anterior/posterior), ajustes e alerta de estoque crítico |
| PDV especializado + carrinho | Tela *Nova venda* com carrinho em sessão, desconto, finalização com pagamento ou "pagar depois" |
| Pedidos e orçamentos; consignação, bonificação, limite de crédito | Pedidos (lista/kanban, filtros, cartões por situação), orçamentos com conversão em pedido, *Tipos de lançamento* (consignação/bonificação não geram financeiro), limite de crédito validado no Crediário |
| NF-e / NFC-e | **Emissão simulada** com chave de 44 dígitos (DV módulo 11), protocolo fictício e DANFE simulado |
| Financeiro (contas a pagar/receber, fluxo de caixa) | Contas a pagar/receber com baixa, parcelas automáticas, caixas com abertura/fechamento, sangria e suprimento |
| Garantias, trocas e devoluções | Garantia gerada ao faturar; devolução valida quantidade vendida e devolve a peça ao estoque |
| Clientes e fornecedores | Cadastros completos (PF/PJ, endereço, limite, desconto padrão) |
| Oficina e serviços | Catálogo de serviços e ordens de serviço com total calculado |
| Relatórios e indicadores | Painel (pedidos, pendentes de faturamento, ticket médio, conversão pedido→NF-e, evolução diária, vendedores, categorias, top clientes, alertas) e 8 relatórios |
| Pagamento por PIX, débito, crédito, dinheiro etc. | **Pagamento simulado** por estratégias (seção 5) |

**Fora do escopo (a referência cita, mas exigiria integrações reais):** TEF com maquininha, conciliação bancária automática, integração real com WhatsApp
(existe apenas a *origem de venda* "WhatsApp"), SEFAZ/SPED/CT-e/MDF-e e cálculo tributário real.

---

## 3. Arquitetura (Clean Architecture / Hexagonal)

```
br.com.javaricci
├── AplicacaoGestaoLojaAutoPecas          ← ponto de entrada (Spring Boot)
├── dominio                                ← núcleo: não depende de Spring Web nem de banco
│   ├── modelo        entidades (POJOs com getters/setters, sem Lombok)
│   ├── repositorio   PORTAS (interfaces): RepositorioCrud<T>, ConsultaOpcoes, ConsultaTabelaApoio, SaldoEstoque, Consulta*...
│   ├── consulta      modelos de leitura (records): LinhaPedidoVenda, ResumoPeriodo, Relatorio...
│   ├── constante     códigos fixos das tabelas de apoio (CodigoFormaPagamento.PIX ...) e NomeTabela
│   └── excecao       RegraNegocioExcecao, RecursoNaoEncontradoExcecao
├── aplicacao                              ← casos de uso (regras de negócio)
│   ├── servico       ServicoCrudBase<T> + serviços (estoque, financeiro, caixa, orçamento, compra, nota fiscal, devolução...)
│   ├── venda         ServicoVenda (fachada), ServicoFluxoPedido (estados), validadores, tratadores de transição, Builder
│   ├── pagamento     Strategy + Factory do pagamento simulado
│   ├── evento        eventos de domínio e observadores (baixa de estoque, contas a receber, caixa)
│   └── seguranca     autenticação (BCrypt) e UsuarioLogado
├── infraestrutura                         ← ADAPTADORES de saída
│   ├── persistencia  Repositorio*Jdbc (JdbcTemplate), RepositorioJdbcBase<T>, Consulta*Jdbc, CatalogoRotulos
│   └── configuracao  MVC, interceptador de login/perfis, BCrypt
└── apresentacao                           ← ADAPTADORES de entrada (web)
    ├── controlador   ControladorCrudBase<T> + controladores de tela
    └── tela          DescritorTela/CampoTela (metadados das telas), carrinho em sessão
```
**Regra de dependência:** `apresentacao → aplicacao → dominio ← infraestrutura`. Serviços conhecem apenas as *portas*; o JDBC é detalhe plugado por injeção.

### Insert, Update, Delete e Lista separados
`RepositorioCrud<T>` declara `inserir`, `atualizar`, `excluir`, `listar` (e `buscarPorId`) como métodos distintos; `RepositorioJdbcBase<T>` os implementa com `JdbcTemplate`
e cada adaptador (ex.: `RepositorioClienteJdbc`) fornece seus SQLs (`sqlInsercao`, `sqlAtualizacao`, `sqlExclusao`, `sqlConsulta`). Os controladores também têm ações separadas
(`novo`, `editar`, `salvar`, `excluir`, `listar`).

### Tabelas no lugar de enums
Nenhuma classe `enum` de negócio. Valores como situação do pedido, forma de pagamento, tipo de movimento de estoque etc. são **tabelas de apoio** (`situacao_pedido`,
`forma_pagamento`, `tipo_movimento_estoque`, ... — 22 tabelas), editáveis na tela *Tabelas de apoio*. O código Java usa **constantes de texto** (`CodigoSituacaoPedido.SEPARADO`)
para os códigos que as regras precisam conhecer, e resolve o `id` via `ConsultaTabelaApoio` (com cache). As transições de situação do pedido também ficam em tabela (`transicao_situacao_pedido`).

### Padrões de projeto utilizados
| Padrão | Onde |
|---|---|
| **Repository / Ports & Adapters** | `RepositorioCrud<T>` (porta) × `Repositorio*Jdbc` (adaptador) |
| **Template Method** | `RepositorioJdbcBase`, `ServicoCrudBase` (ganchos `validar`, `antesDeInserir`...), `ControladorCrudBase` |
| **Strategy** | `EstrategiaPagamento` e suas 8 implementações |
| **Factory** | `FabricaEstrategiaPagamento` |
| **State (dirigido por tabela)** | `ServicoFluxoPedido` + `transicao_situacao_pedido` |
| **Chain of Responsibility** | `ValidadorVenda` / `ValidadorPagamentoVenda` (cadeia ordenada por `@Order`) |
| **Observer** | `PedidoCriadoEvento`, `PagamentoRegistradoEvento` e `OuvintesDeVenda` |
| **Builder** | `DadosVenda.Construtor` |
| **Facade** | `ServicoVenda` (orquestra criação do pedido e pagamento) |
| **Command-like handlers** | `TratadorTransicao` (aprovação, nota fiscal, cancelamento) |
| **Descriptor / Metadata-driven UI** | `DescritorTela` + `CampoTela` geram listas e formulários genéricos |
| **Flyweight (cache)** | `ConsultaTabelaApoioJdbc` |
| **Interceptor** | `InterceptadorAutenticacao` |
| **Singleton** | beans Spring; carrinho com escopo de sessão |

### Princípios SOLID
- **S** — cada validador, tratador, estratégia e observador tem uma única responsabilidade.
- **O** — nova forma de pagamento = nova classe `EstrategiaPagamento`; nova entidade CRUD = uma classe de entidade + adaptador + descritor.
- **L** — qualquer `RepositorioCrud<T>`/`ServicoCrudBase<T>` é substituível pela base.
- **I** — portas pequenas e específicas (`SaldoEstoque`, `ConsultaCaixa`, `ConsultaFinanceiro`...).
- **D** — regras dependem de interfaces do domínio, nunca de `JdbcTemplate`.

---

## 4. Regras de negócio principais (resumo)

1. **Pedido de venda**: nasce em *Pedido Criado*; o estoque é **baixado na criação** (reserva da peça). Fluxo: Pedido Criado → (Pagamento em Análise) → Pagamento Aprovado → Separado → Nota Fiscal Emitida; pode ser **Cancelado** em quase todas as etapas.
2. **Cancelar** devolve as peças ao estoque (`ESTORNO_VENDA`), cancela contas a receber abertas, estorna pagamentos, cancela a nota e lança estorno no caixa quando o recebimento foi em dinheiro.
3. **Desconto** de até 10% para qualquer vendedor; acima disso só Gerente/Administrador; nunca acima do subtotal.
4. **Estoque nunca fica negativo**; só `ServicoEstoque` altera o saldo e cada alteração gera um movimento imutável.
5. **Dinheiro** exige caixa aberto do operador. **Crediário** respeita limite de crédito (limite − contas em aberto).
6. **Consignação/Bonificação** não geram pagamento nem contas a receber.
7. **Compra** só movimenta estoque e gera contas a pagar ao ser **recebida**; atualiza o custo do produto.
8. **Devolução** não pode exceder o vendido (descontando devoluções anteriores); ao concluir, a peça volta ao estoque.
9. **Orçamento** vence na data de validade (vira *Expirado*); só aberto/aprovado e vigente pode virar pedido.
10. **Perfis**: `/seguranca` só Administrador; `/apoio` Administrador e Gerente; `/financeiro` Administrador, Gerente, Caixa e Financeiro; `/compras` Administrador, Gerente, Comprador e Estoquista.

## 5. Pagamento simulado

| Forma | Regra da simulação | Resultado |
|---|---|---|
| Dinheiro | valor recebido ≥ total; calcula troco | Aprovado / Recusado |
| PIX | gera código "copia e cola" fictício | Aprovado na hora |
| Débito | aprova até R$ 3.000,00 | Aprovado / Recusado |
| Crédito | aprova; acima de R$ 5.000,00 vai para análise antifraude | Aprovado / Pendente |
| Boleto | gera linha digitável fictícia | Pendente → pedido "Pagamento em Análise" |
| Transferência | aguarda conciliação | Pendente |
| Cheque | aguarda compensação | Pendente |
| Crediário | limite de crédito do cliente | Aprovado / Recusado |
| Outras (criadas pelo usuário) | regra genérica: aprova se "liquidação imediata", senão pendente | — |

Pagamento **recusado** não grava pagamento: o pedido continua em *Pedido Criado* para nova tentativa. Em *Pagamento em Análise*, use **Avançar para: Pagamento Aprovado**
para confirmar (baixa também as contas a receber).

## 6. Modelo de dados (50 tabelas)
Script completo: `banco/02_criar_tabelas.sql` (tabelas, chaves estrangeiras, índices, `CHECK`s, sequences de numeração e carga inicial das tabelas de apoio + usuário `admin`).

| Tabela | Descrição | Campos principais |
|---|---|---|
| `perfil_usuario` | Perfil de usuário (Tabelas de apoio) | codigo, descricao, ativo |
| `tipo_pessoa` | Tipo de pessoa (Tabelas de apoio) | codigo, descricao, ativo |
| `unidade_medida` | Unidade de medida (Tabelas de apoio) | codigo, descricao, sigla, ativo |
| `forma_pagamento` | Forma de pagamento (Tabelas de apoio) | codigo, descricao, permite_parcelamento, maximo_parcelas, taxa_percentual, liquidacao_imediata, … |
| `situacao_pedido` | Situação do pedido (Tabelas de apoio) | codigo, descricao, ordem, cor, finalizadora, ativo |
| `transicao_situacao_pedido` | Transição de situação do pedido (Tabelas de apoio) | situacao_origem_id, situacao_destino_id |
| `situacao_pagamento` | Situação do pagamento (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_conta` | Situação da conta (Tabelas de apoio) | codigo, descricao, ativo |
| `tipo_movimento_estoque` | Tipo de movimento de estoque (Tabelas de apoio) | codigo, descricao, entrada, ativo |
| `situacao_orcamento` | Situação do orçamento (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_ordem_servico` | Situação da ordem de serviço (Tabelas de apoio) | codigo, descricao, ativo |
| `tipo_nota_fiscal` | Tipo de nota fiscal (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_nota_fiscal` | Situação da nota fiscal (Tabelas de apoio) | codigo, descricao, ativo |
| `motivo_devolucao` | Motivo de devolução (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_devolucao` | Situação da devolução (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_garantia` | Situação da garantia (Tabelas de apoio) | codigo, descricao, ativo |
| `categoria_venda` | Categoria de venda (Tabelas de apoio) | codigo, descricao, ativo |
| `tipo_lancamento` | Tipo de lançamento (Tabelas de apoio) | codigo, descricao, gera_financeiro, ativo |
| `origem_venda` | Origem da venda (Tabelas de apoio) | codigo, descricao, ativo |
| `situacao_caixa` | Situação do caixa (Tabelas de apoio) | codigo, descricao, ativo |
| `tipo_movimento_caixa` | Tipo de movimento de caixa (Tabelas de apoio) | codigo, descricao, entrada, ativo |
| `situacao_compra` | Situação da compra (Tabelas de apoio) | codigo, descricao, ativo |
| `usuario` | Usuário (Segurança) | nome, login, email, perfil_id, ativo, senha_hash |
| `categoria_produto` | Categoria de produto (Estoque) | nome, descricao, ativo |
| `marca` | Marca (Estoque) | nome, pais_origem, ativo |
| `montadora` | Montadora (Catálogo de aplicações) | nome, ativo |
| `modelo_veiculo` | Modelo de veículo (Catálogo de aplicações) | montadora_id, nome, motorizacao, ano_inicial, ano_final, ativo |
| `localizacao_estoque` | Localização no estoque (Estoque) | codigo, descricao, ativo |
| `fornecedor` | Fornecedor (Cadastros) | razao_social, nome_fantasia, tipo_pessoa_id, cpf_cnpj, inscricao_estadual, telefone, … |
| `cliente` | Cliente (Cadastros) | nome, tipo_pessoa_id, cpf_cnpj, inscricao_estadual, telefone, email, … |
| `vendedor` | Vendedor (Cadastros) | nome, cpf, telefone, email, comissao_percentual, ativo |
| `produto` | Produto (Estoque) | codigo_interno, codigo_fabricante, codigo_barras, descricao, categoria_id, marca_id, … |
| `aplicacao_produto` | Aplicação do produto (Catálogo de aplicações) | produto_id, modelo_veiculo_id, ano_inicial, ano_final, observacao |
| `servico` | Serviço de oficina (Oficina) | descricao, preco_venda, tempo_estimado_minutos, ativo |
| `orcamento` | Orçamento (Vendas) | numero, cliente_id, vendedor_id, situacao_id, data_emissao, validade, … |
| `item_orcamento` | Item de orçamento (Vendas) | orcamento_id, produto_id, quantidade, preco_unitario, total |
| `pedido_venda` | Pedido de venda (Vendas) | numero, cliente_id, vendedor_id, categoria_venda_id, tipo_lancamento_id, origem_venda_id, … |
| `item_pedido_venda` | Item do pedido (Vendas) | pedido_venda_id, produto_id, quantidade, preco_unitario, desconto, total, … |
| `pagamento` | Pagamento (Vendas) | pedido_venda_id, forma_pagamento_id, situacao_id, valor, parcelas, valor_recebido, … |
| `nota_fiscal` | Nota fiscal (Fiscal) | pedido_venda_id, tipo_id, situacao_id, numero, serie, chave_acesso, … |
| `compra` | Compra (Compras) | numero, fornecedor_id, situacao_id, numero_nota_fornecedor, data_compra, data_recebimento, … |
| `item_compra` | Item de compra (Compras) | compra_id, produto_id, quantidade, custo_unitario, total |
| `movimento_estoque` | Movimento de estoque (Estoque) | produto_id, tipo_movimento_id, quantidade, saldo_anterior, saldo_posterior, custo_unitario, … |
| `conta_receber` | Conta a receber (Financeiro) | cliente_id, pedido_venda_id, descricao, numero_documento, parcela, total_parcelas, … |
| `conta_pagar` | Conta a pagar (Financeiro) | fornecedor_id, compra_id, descricao, numero_documento, parcela, total_parcelas, … |
| `garantia` | Garantia (Pós-venda) | produto_id, cliente_id, pedido_venda_id, data_inicio, data_fim, situacao_id, … |
| `devolucao` | Troca / Devolução (Pós-venda) | pedido_venda_id, produto_id, cliente_id, quantidade, motivo_id, valor_reembolso, … |
| `ordem_servico` | Ordem de serviço (Oficina) | numero, cliente_id, vendedor_id, placa, veiculo, quilometragem, … |
| `caixa` | Caixa (Financeiro) | operador_id, data_abertura, data_fechamento, valor_abertura, valor_fechamento, situacao_id |
| `movimento_caixa` | Movimento de caixa (Financeiro) | caixa_id, tipo_movimento_id, descricao, valor, data_hora |

## 7. Estrutura de pastas
```
GestaoLojaAutoPecas/
├── pom.xml · README.md · manual.md · docker-compose.yml · executar.sh/.bat
├── banco/01_criar_banco.sql · banco/02_criar_tabelas.sql
└── src
    ├── main/java/br/com/javaricci/...        (camadas acima)
    ├── main/resources/application.properties
    ├── main/resources/templates              (Thymeleaf: layout, crud genérico, vendas, orçamentos, compras, fiscal, relatórios)
    ├── main/resources/static/css|js          (CSS responsivo e JavaScript sem dependências)
    └── test/java                             (JUnit 5)
```
As entidades, repositórios JDBC, serviços e controladores de CRUD simples seguem um padrão idêntico e foram produzidos por um gerador a partir de um modelo declarativo;
o resultado é código comum e legível, sem dependência do gerador.

## 8. Limitações conhecidas
- Notas fiscais e pagamentos são **simulações** (sem SEFAZ, adquirente ou banco).
- Listagens carregam todos os registros e filtram/paginam no navegador — adequado para centenas/milhares de linhas; para volumes maiores, implemente paginação no repositório.
- Itens da ordem de serviço são valores totais (peças e serviços), sem detalhamento por item.
- Senhas usam BCrypt, mas não há bloqueio por tentativas nem recuperação de senha.

## 9. Solução de problemas
- **"Entra direto como admin" depois de reiniciar/recompilar:** o Spring DevTools mantém as sessões entre reinícios automáticos. O projeto já define `server.servlet.session.persistent=false`; se ainda assim o navegador estiver logado, clique em **Sair** (ou acesse `/sair`) e entre novamente. O botão Voltar do navegador não reabre telas após sair (as páginas são enviadas com `Cache-Control: no-store`).
- **Navegador pedindo `favicon.ico` / `sw.js`:** respondem 404 simples, sem tela de erro. O ícone do sistema é `static/favicon.svg`.
- **Erro ao subir a aplicação:** confira o banco (`banco/01_criar_banco.sql` e `02_criar_tabelas.sql`) e as variáveis `BANCO_URL`, `BANCO_USUARIO`, `BANCO_SENHA`.

