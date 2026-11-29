# Sistema de Controle de Estoque e Vendas --- Recanto Nordestino

**Versão:** 0.3 --- Requisitos complementados para prototipação\
**Data:** 26/11/2026\
**Status:** Especificação preliminar para validação e construção do
protótipo interativo

------------------------------------------------------------------------

## 1. Contextualização

O Recanto Nordestino é um bar e restaurante familiar que necessita
melhorar a organização e o controle de seus produtos e movimentações de
estoque.

Atualmente, o controle é realizado manualmente, por meio de cadernos,
anotações e memória dos responsáveis pelo estabelecimento. Esse processo
dificulta o acompanhamento preciso das quantidades disponíveis, das
entradas e saídas, das perdas e das datas de validade.

O sistema proposto deverá centralizar essas informações, facilitar as
operações diárias e fornecer uma visão organizada da situação do
estoque.

Os principais usuários serão:

-   **Proprietário:** responsável pela administração do estabelecimento,
    pelo cadastro de produtos e pelas operações que exigem autorização
    administrativa.
-   **Funcionários:** responsáveis pelas operações cotidianas, como
    registro de atendimentos, movimentações e consultas, de acordo com
    as permissões que forem definidas.

## 2. Problema identificado

O processo atual apresenta dificuldades como:

-   Falta de precisão no controle das quantidades disponíveis.
-   Falta de produtos durante o funcionamento.
-   Desperdícios e perdas que podem não ser registrados adequadamente.
-   Dificuldade para acompanhar entradas e saídas.
-   Ausência de controle organizado de validade e lotes.
-   Dificuldade para identificar divergências entre o estoque físico e o
    registrado.
-   Dependência de anotações manuais e da memória dos responsáveis.

## 3. Objetivo geral

Desenvolver um sistema para auxiliar o controle de estoque e o registro
de vendas do Recanto Nordestino, centralizando informações sobre
produtos, entradas, saídas, atendimentos, perdas, consumo interno,
inventários e alertas.

## 4. Objetivos específicos

1.  Centralizar o cadastro e o gerenciamento dos produtos.
2.  Controlar entradas e saídas de estoque.
3.  Registrar vendas por meio de atendimentos associados a comandas
    físicas ou à identificação do cliente.
4.  Controlar perdas e consumo interno separadamente das vendas.
5.  Controlar lotes, datas de validade e estoque mínimo.
6.  Permitir inventários físicos periódicos.
7.  Identificar divergências entre o estoque registrado e o estoque
    físico.
8.  Manter histórico das movimentações e identificar os responsáveis.
9.  Diferenciar as permissões do proprietário e dos funcionários.
10. Disponibilizar informações importantes em um painel administrativo.
11. Preparar a estrutura para uma possível integração futura com um
    sistema de caixa ou vendas.

## 5. Informações obtidas e decisões tomadas

### 5.1 Usuários e permissões

-   O sistema terá, inicialmente, os perfis de proprietário e
    funcionário.
-   Somente o proprietário poderá cadastrar, editar ou desativar
    produtos.
-   As demais permissões dos funcionários --- como inventário, ajustes e
    cancelamentos --- ainda deverão ser definidas.
-   Cada usuário deverá possuir identificação individual para permitir
    rastreabilidade das operações.

### 5.2 Produtos e unidades de controle

-   As categorias iniciais serão **Bebidas** e **Alimentos**.
-   Produtos poderão ser controlados por unidade ou peso.
-   Bebidas vendidas em doses deverão ter o estoque controlado pela
    quantidade/volume da garrafa, com conversão automática das doses
    consumidas.
-   Produtos comprados em embalagens diferentes da unidade de controle
    deverão permitir conversão. Exemplo: uma caixa com 12 latas
    corresponde a 12 unidades.
-   O controle de alimentos por peso e a precisão decimal ainda precisam
    ser definidos em detalhe.

### 5.3 Vendas e atendimentos

-   O estabelecimento utilizará comandas físicas entregues aos clientes.
-   O atendimento digital poderá ser identificado pelo número da comanda
    física ou pelo nome do cliente.
-   O funcionário registrará digitalmente os produtos e as quantidades
    consumidas.
-   Novos itens poderão ser adicionados enquanto o atendimento estiver
    aberto.
-   O pagamento ocorrerá ao final do consumo.
-   O funcionário deverá registrar a confirmação do recebimento no
    sistema.
-   A baixa definitiva do estoque ocorrerá após a confirmação do
    pagamento e a finalização do atendimento.
-   Atendimentos abertos não reservam nem descontam quantidades do
    estoque.

### 5.4 Inventário

-   Será realizada conferência física periódica.
-   O responsável informará as quantidades encontradas.
-   O sistema comparará o estoque físico com o saldo registrado e
    apresentará as divergências.
-   O ajuste não deverá ocorrer automaticamente antes da análise e
    confirmação por usuário autorizado.

### 5.5 Escopo do protótipo

-   O protótipo deverá ser interativo, com cadastros e movimentações
    simuladas.
-   Não será necessário implementar, nesta etapa, banco de dados de
    produção, autenticação real, integração financeira ou integração com
    caixa.
-   As operações simuladas deverão respeitar as regras de negócio e
    manter coerência entre as telas.

## 6. Requisitos funcionais

### 6.1 Cadastro e gerenciamento de produtos

**RF-001 --- Cadastro de produtos**\
Permitir cadastrar produtos contendo nome, categoria, unidade de
controle, estoque mínimo e demais informações necessárias. Quando
aplicável, permitir configurar lote, validade e conversões. Somente o
proprietário poderá cadastrar produtos.

**RF-002 --- Consulta de produtos**\
Permitir visualizar, pesquisar e filtrar produtos por nome e categoria.

**RF-003 --- Edição e desativação**\
Permitir que o proprietário edite informações e desative produtos sem
apagar seu histórico de movimentações.

### 6.2 Entradas de estoque

**RF-004 --- Registro de entradas**\
Permitir registrar recebimentos de produtos, incluindo produto,
quantidade, data, lote e validade quando aplicável, além do responsável
pelo registro.

**RF-005 --- Conversão de embalagens**\
Permitir converter embalagens de compra para a unidade utilizada no
controle de estoque. Exemplo: uma caixa com 12 latas deve representar 12
unidades no estoque.

### 6.3 Saídas e movimentações

**RF-006 --- Registro de saídas**\
Permitir registrar saídas de produtos, diferenciando venda, perda,
consumo interno e ajuste de inventário.

**RF-007 --- Controle de lotes**\
Manter lotes separados, com suas respectivas quantidades e datas de
validade.

**RF-008 --- Consulta de saldo e histórico**\
Permitir consultar o saldo atual e o histórico de movimentações de cada
produto.

### 6.4 Registro de vendas e atendimentos

**RF-009 --- Registro de vendas**\
Permitir registrar vendas por meio de atendimentos associados a comandas
físicas ou à identificação do cliente, reunindo produtos consumidos e
respectivas quantidades.

**RF-010 --- Conferência de consumo**\
Permitir utilizar vendas finalizadas para calcular o consumo esperado
dos produtos e comparar os resultados com as quantidades apuradas no
inventário.

**RF-026 --- Abertura de atendimento**\
Permitir iniciar um atendimento informando o número da comanda física ou
o nome do cliente. Cada atendimento deverá possuir um identificador
próprio.

**RF-027 --- Inclusão de itens**\
Permitir adicionar produtos e quantidades a um atendimento aberto.

**RF-028 --- Alteração de itens**\
Permitir alterar quantidades ou remover itens enquanto o atendimento
estiver aberto, respeitando as permissões do usuário e preservando o
histórico necessário.

**RF-029 --- Consulta de atendimentos**\
Permitir consultar atendimentos abertos, aguardando pagamento,
finalizados e cancelados.

**RF-030 --- Fechamento da conta**\
Apresentar os produtos consumidos, quantidades, valores unitários e
valor total do atendimento.

**RF-031 --- Registro de pagamento**\
Permitir registrar a confirmação do pagamento realizado pelo cliente.

**RF-032 --- Finalização do atendimento**\
Permitir encerrar o atendimento após a confirmação do pagamento e o
processamento das movimentações correspondentes.

**RF-033 --- Baixa de estoque por atendimento**\
Registrar as saídas dos produtos consumidos após a finalização do
atendimento, sem duplicar movimentações.

**RF-034 --- Cancelamento e correção**\
Permitir tratar cancelamentos e correções, preservando o histórico e
registrando os estornos necessários.

### 6.5 Perdas e consumo interno

**RF-011 --- Registro de perdas**\
Permitir registrar produtos perdidos, informando quantidade e motivo.

**RF-012 --- Registro de consumo interno**\
Permitir registrar produtos utilizados pelo próprio estabelecimento,
separadamente das vendas e perdas.

### 6.6 Inventário e ajustes

**RF-013 --- Ajuste de estoque**\
Permitir registrar ajustes decorrentes de divergências, com
justificativa, identificação do responsável e autorização adequada.

**RF-022 --- Inventário físico**\
Permitir realizar conferências periódicas, informando as quantidades
encontradas fisicamente.

**RF-023 --- Identificação de divergências**\
Comparar as quantidades físicas com os saldos registrados no sistema.

**RF-024 --- Histórico de inventários**\
Manter histórico das conferências realizadas, contendo data, responsável
e divergências encontradas.

### 6.7 Estoque mínimo e validade

**RF-014 --- Estoque mínimo**\
Permitir configurar uma quantidade mínima para cada produto e gerar
alertas quando o saldo for igual ou inferior ao limite estabelecido.

**RF-015 --- Alertas de validade**\
Identificar produtos com lotes próximos do vencimento e produtos
vencidos.

### 6.8 Autenticação e permissões

**RF-016 --- Autenticação**\
Prever acesso por meio de credenciais individuais na implementação
definitiva.

**RF-017 --- Controle de permissões**\
Diferenciar as permissões do proprietário e dos funcionários.

**RF-025 --- Controle de acesso ao cadastro**\
Somente o proprietário poderá cadastrar, editar ou desativar produtos.

### 6.9 Acesso e evolução futura

**RF-018 --- Acesso por dispositivos**\
Permitir utilização em computadores e celulares, mantendo os dados
compartilhados na implementação definitiva.

**RF-019 --- Preparação para integração futura**\
Estruturar a solução considerando uma futura integração com sistemas de
caixa e vendas, sem implementar essa integração no MVP atual.

## 7. Regras de negócio

**RN-001 --- Controle de saldo**\
O sistema não deverá permitir que uma movimentação gere saldo negativo
silenciosamente. Quando houver divergência decorrente de consumo já
realizado, a ocorrência deverá ser registrada e sinalizada para análise.

**RN-002 --- Controle de lotes**\
Produtos controlados por lote deverão manter quantidades e datas de
validade individualizadas.

**RN-003 --- Conversão de embalagens**\
Cada produto deverá possuir uma conversão definida quando for comprado
em embalagem diferente de sua unidade de controle.

**RN-004 --- Bebidas por dose**\
Bebidas vendidas em doses deverão possuir uma medida padrão e uma
relação entre a capacidade da garrafa e o volume da dose.

**RN-005 --- Tipos de saída**\
Toda saída deverá ser classificada como venda, perda, consumo interno ou
ajuste de inventário.

**RN-006 --- Consumo esperado**\
Vendas finalizadas deverão alimentar o cálculo de consumo esperado, sem
duplicar movimentações.

**RN-007 --- Fechamento e responsáveis**\
Cada atendimento deverá possuir identificação do período e dos
responsáveis pelo registro e encerramento.

**RN-008 --- Divergências**\
O sistema deverá apresentar divergências sem atribuir automaticamente
uma causa.

**RN-009 --- Ajustes**\
Ajustes deverão possuir justificativa e autorização adequada.

**RN-010 --- Validade e FEFO**\
O sistema deverá priorizar a utilização de lotes válidos com vencimento
mais próximo (FEFO). Produtos vencidos deverão ser sinalizados e não
deverão ser tratados como disponíveis para venda normal. O tratamento de
produtos vencidos ainda deverá ser validado com o estabelecimento.

**RN-011 --- Estoque mínimo**\
Gerar alerta quando o saldo for igual ou inferior à quantidade mínima
configurada.

**RN-012 --- Histórico**\
Preservar o histórico e identificar responsáveis por correções e
ajustes.

**RN-013 --- Permissões**\
Cada usuário poderá executar somente operações autorizadas para seu
perfil.

**RN-014 --- Consistência**\
O sistema deverá manter a consistência dos dados mesmo quando houver
operações simultâneas.

**RN-015 --- Identificação de atendimento**\
Cada atendimento deverá possuir identificação própria e poderá ser
localizado pelo número da comanda física ou pelo nome do cliente.

**RN-016 --- Atendimento aberto**\
Permitir adicionar novos itens e alterar itens existentes enquanto o
atendimento estiver aberto, conforme as permissões.

**RN-017 --- Estoque não reservado**\
Atendimentos abertos não deverão reservar nem descontar quantidades do
estoque.

**RN-018 --- Registro de consumo**\
Os produtos e quantidades deverão permanecer associados ao atendimento
até seu encerramento.

**RN-019 --- Fechamento da conta**\
Calcular o valor total dos produtos registrados no atendimento.

**RN-020 --- Confirmação de pagamento**\
O atendimento somente poderá ser marcado como pago após a confirmação do
recebimento pelo funcionário.

**RN-021 --- Baixa única**\
A baixa definitiva deverá ocorrer no encerramento do atendimento, uma
única vez.

**RN-022 --- Rastreabilidade**\
Identificar o responsável pelo registro do atendimento, pelo pagamento e
pela finalização.

**RN-023 --- Cancelamento e estorno**\
Cancelamentos e correções de atendimentos finalizados deverão preservar
o histórico e registrar os estornos necessários.

**RN-024 --- Conversão por dose**\
Converter o volume consumido em doses para a unidade de controle da
bebida no estoque.

**RN-025 --- Validação de estoque**\
Verificar novamente os saldos no momento da finalização, considerando os
produtos consumidos. Se o saldo registrado for insuficiente para um
consumo que já ocorreu, o sistema deverá sinalizar a divergência,
preservar o registro da venda e permitir sua análise e regularização por
ajuste autorizado. Não deverá apagar nem rejeitar o consumo efetivamente
realizado.

## 8. Regras específicas do controle de estoque

### 8.1 Bebidas vendidas por dose

O estoque deverá controlar a garrafa e seu volume restante, e não
cadastrar cada dose como um produto independente.

Exemplo:

-   Produto: Cachaça.
-   Capacidade da garrafa: 1.000 ml.
-   Dose padrão: 50 ml.
-   Quantidade inicial: 1 garrafa.

Ao registrar quatro doses consumidas:

-   Volume consumido: 4 × 50 ml = 200 ml.
-   Volume restante: 800 ml.

O sistema deverá permitir trabalhar com garrafas parcialmente consumidas
e controlar o volume restante. As medidas padrão de cada bebida ainda
deverão ser confirmadas.

### 8.2 Alimentos por peso

Permitir controlar produtos por peso, utilizando unidades como gramas e
quilogramas, com precisão decimal adequada. A unidade e a precisão
definitivas ainda deverão ser definidas.

### 8.3 Conversão de embalagens

Exemplo:

-   Produto: refrigerante em lata.
-   Embalagem de compra: caixa com 12 unidades.
-   Entrada: 3 caixas.
-   Quantidade adicionada ao estoque: 36 unidades.

### 8.4 Lotes e validade

O mesmo produto poderá possuir vários lotes com datas de validade
diferentes. O sistema deverá apresentar os lotes individualmente e
considerar a regra FEFO para orientar as saídas.

## 9. Fluxos de utilização

### 9.1 Fluxo principal --- Atendimento e venda por comanda

1.  O cliente recebe uma comanda física numerada ou é identificado pelo
    nome.
2.  O funcionário abre o atendimento no sistema, informando o número da
    comanda ou o nome do cliente.
3.  O funcionário registra os produtos e as quantidades solicitadas.
4.  O atendimento permanece aberto enquanto houver consumo.
5.  Novos produtos poderão ser adicionados durante o atendimento.
6.  Quando o cliente encerrar o consumo, o funcionário solicita o
    fechamento da conta.
7.  O sistema apresenta os itens, as quantidades e o valor total.
8.  O cliente realiza o pagamento.
9.  O funcionário confirma o recebimento no sistema.
10. O sistema finaliza o atendimento e registra as saídas de estoque.
11. O histórico do atendimento é preservado.

### 9.2 Fluxo alternativo --- Inclusão de novos produtos

1.  O atendimento já está aberto.
2.  O cliente solicita novos produtos.
3.  O funcionário localiza o atendimento.
4.  Adiciona os novos itens e quantidades.
5.  O sistema atualiza a conta.
6.  O atendimento permanece aberto e não há baixa nem reserva de
    estoque.

### 9.3 Fluxo alternativo --- Pagamento não confirmado

1.  O cliente solicita o fechamento da conta.
2.  O sistema calcula o valor total.
3.  O pagamento ainda não foi realizado ou confirmado.
4.  O atendimento permanece aguardando pagamento.
5.  Nenhuma baixa definitiva é realizada.
6.  Após a confirmação do recebimento, o atendimento poderá ser
    finalizado.

### 9.4 Fluxo alternativo --- Divergência no estoque

1.  O cliente encerra o consumo e solicita o fechamento da conta.
2.  O sistema calcula o valor total.
3.  O pagamento é confirmado.
4.  No processamento das saídas, o sistema identifica saldo insuficiente
    para algum produto.
5.  O sistema preserva o registro do consumo e sinaliza a divergência.
6.  A ocorrência fica disponível para análise do responsável.
7.  A diferença é investigada e tratada por inventário ou ajuste
    autorizado.

Como o consumo já aconteceu, a divergência não deverá fazer a venda
desaparecer nem impedir seu registro.

### 9.5 Fluxo alternativo --- Cancelamento

-   **Atendimento aberto:** poderá ser cancelado sem baixa de estoque,
    com registro do motivo.
-   **Atendimento finalizado:** exigirá procedimento autorizado de
    cancelamento ou estorno, com justificativa e registro das
    movimentações correspondentes.

### 9.6 Fluxo --- Registro de perdas e consumo interno

1.  O funcionário acessa a área de movimentações.
2.  Seleciona perda ou consumo interno.
3.  Escolhe o produto e informa a quantidade.
4.  Informa o motivo, quando aplicável.
5.  O sistema verifica o saldo e registra a movimentação.
6.  A saída é apresentada no histórico, separadamente das vendas.

### 9.7 Fluxo --- Inventário físico

1.  O responsável inicia uma conferência de estoque.
2.  Consulta os produtos cadastrados.
3.  Conta fisicamente as quantidades disponíveis.
4.  Informa as quantidades encontradas.
5.  O sistema compara a quantidade física com o saldo registrado.
6.  Apresenta as divergências.
7.  Um responsável autorizado analisa e confirma os ajustes.
8.  O sistema registra os ajustes e preserva o histórico.

### 9.8 Fluxo --- Cadastro de produtos

1.  O proprietário acessa a área de produtos.
2.  Seleciona a opção de cadastro.
3.  Informa os dados do produto.
4.  Define categoria e unidade de controle.
5.  Quando necessário, informa conversão de embalagem, volume da
    garrafa, medida da dose, lote e validade.
6.  O sistema valida as informações.
7.  O produto é cadastrado e fica disponível para as movimentações.

## 10. Estados dos atendimentos

O atendimento deverá possuir os seguintes estados:

-   **Aberto:** atendimento em andamento; novos produtos podem ser
    adicionados.
-   **Aguardando pagamento:** consumo encerrado e conta calculada,
    aguardando confirmação do recebimento.
-   **Finalizado:** pagamento confirmado, atendimento encerrado e
    movimentações processadas.
-   **Cancelado:** atendimento encerrado por cancelamento, com motivo
    registrado.

A baixa definitiva não deverá ocorrer enquanto o atendimento estiver
aberto ou aguardando pagamento. Ela ocorrerá após a confirmação do
pagamento e a finalização.

## 11. Requisitos não funcionais

**RNF-001 --- Usabilidade:** interface simples e intuitiva, adequada à
utilização durante a rotina de um bar e restaurante.

**RNF-002 --- Responsividade:** funcionar em computadores, tablets e
celulares.

**RNF-003 --- Segurança:** prever autenticação e controle de permissões.

**RNF-004 --- Dados centralizados:** permitir que usuários autorizados
acessem informações compartilhadas.

**RNF-005 --- Persistência:** informações deverão permanecer salvas após
o encerramento da sessão na implementação definitiva.

**RNF-006 --- Integridade:** evitar inconsistências durante operações
simultâneas.

**RNF-007 --- Backup:** prever mecanismos de cópia de segurança e
restauração na implementação definitiva.

**RNF-008 --- Conectividade:** o comportamento do sistema sem internet
ainda deverá ser definido e testado.

## 12. Diretrizes de identidade visual e interface

O sistema deverá combinar uma interface administrativa moderna com a
identidade cultural nordestina e o estilo rústico do Recanto Nordestino.

### 12.1 Conceito visual

-   Moderno, organizado e responsivo.
-   Identidade inspirada na cultura nordestina e na atmosfera de um bar
    regional.
-   Elementos rústicos utilizados com equilíbrio.
-   Interface profissional, sem aparência de ERP genérico.
-   Priorizar legibilidade e facilidade de uso nas operações diárias.

### 12.2 Paleta de cores sugerida

-   Marrom-escuro: `#5A321C`
-   Marrom-madeira: `#8B4513`
-   Laranja queimado: `#D2691E`
-   Amarelo-ouro: `#E9C46A`
-   Bege-claro: `#F5F1E6`
-   Grafite: `#2E2E2E`
-   Verde discreto para indicadores positivos.
-   Vermelho discreto para alertas e situações críticas.

### 12.3 Elementos visuais

Utilizar, principalmente na identidade da marca e em detalhes
decorativos:

-   Madeira e texturas naturais.
-   Cordas e detalhes artesanais.
-   Cactos e mandacarus.
-   Xilogravura e ilustrações regionais.
-   Elementos inspirados no sertão nordestino.
-   Referências discretas à culinária e à cultura popular nordestina.

Evitar excesso de texturas e ilustrações nas telas operacionais.

### 12.4 Componentes e navegação

-   Navegação lateral fixa no desktop e adaptável em dispositivos
    menores.
-   Cards com cantos levemente arredondados.
-   Botões consistentes e de fácil identificação.
-   Ícones intuitivos.
-   Tabelas organizadas e fáceis de consultar.
-   Tipografia legível e hierarquia visual clara.
-   Espaçamento adequado entre componentes.

## 13. Estrutura de telas prevista

O menu principal deverá conter:

1.  Dashboard.
2.  Atendimentos.
3.  Produtos.
4.  Estoque.
5.  Entradas.
6.  Movimentações.
7.  Inventário.
8.  Validades e lotes.
9.  Relatórios.
10. Usuários.
11. Configurações.

### 13.1 Dashboard

Apresentar:

-   Quantidade de atendimentos abertos.
-   Quantidade de atendimentos aguardando pagamento.
-   Vendas do dia.
-   Quantidade de produtos cadastrados.
-   Produtos com estoque baixo.
-   Produtos próximos do vencimento.
-   Gráfico de vendas dos últimos sete dias.
-   Movimentações recentes.
-   Alertas importantes.

### 13.2 Produtos

Apresentar listagem, pesquisa por nome, filtros por categoria,
quantidade atual, unidade de controle, estoque mínimo e situação do
produto. Disponibilizar cadastro, edição e desativação conforme as
permissões.

### 13.3 Atendimentos

Apresentar identificador do atendimento, número da comanda física quando
utilizado, nome do cliente quando informado, responsável, data e
horário, quantidade de itens, valor parcial e status.

Permitir abrir atendimentos, pesquisar, filtrar e acessar detalhes.

### 13.4 Detalhes do atendimento

Apresentar identificação, comanda ou nome do cliente, funcionário
responsável, data e horário, produtos, quantidades, valores unitários,
subtotal e total.

Disponibilizar ações para adicionar produtos, alterar itens, remover
itens, fechar conta, registrar pagamento e consultar histórico,
respeitando o estado do atendimento.

### 13.5 Fechamento e pagamento

Apresentar resumo dos produtos consumidos, quantidades, valores
unitários, subtotal, descontos quando aplicáveis e total a pagar.

Permitir registrar forma de pagamento, valor recebido e troco quando
aplicável. As formas de pagamento deverão ser demonstrativas e
configuráveis no protótipo, sem integração financeira real.

### 13.6 Entradas

Formulário para registrar recebimentos, com produto, quantidade, data,
lote, validade e responsável.

### 13.7 Movimentações

Histórico organizado de entradas e saídas, com filtros por produto,
tipo, período e responsável.

### 13.8 Inventário

Permitir iniciar inventário, consultar produtos, informar quantidades
físicas, comparar quantidades físicas e registradas, identificar
divergências, apresentar diferenças e simular confirmação de ajustes
autorizados.

Não alterar automaticamente o estoque antes da confirmação do ajuste.

### 13.9 Validades e lotes

Apresentar produtos próximos do vencimento, vencidos e dentro do prazo,
exibindo produto, lote, quantidade e data de validade.

### 13.10 Relatórios

Criar relatórios demonstrativos de entradas, saídas, vendas, perdas,
consumo interno, ajustes, inventários, produtos com estoque baixo e
produtos próximos do vencimento.

## 14. Requisitos do protótipo interativo

O produto desta etapa é um **protótipo interativo**, não a implementação
definitiva do sistema.

### 14.1 O que deverá ser implementado no protótipo

-   Navegação entre todas as telas.
-   Cadastro simulado de produtos.
-   Edição e desativação simuladas.
-   Pesquisa e filtros funcionais.
-   Registro simulado de entradas.
-   Abertura de atendimentos.
-   Inclusão de produtos nos atendimentos.
-   Alteração e remoção de itens.
-   Cálculo automático de valores.
-   Fechamento de contas.
-   Registro simulado de pagamentos.
-   Finalização de atendimentos.
-   Atualização dos saldos de estoque.
-   Conversão de doses em volume.
-   Registro de perdas e consumo interno.
-   Simulação de inventário.
-   Identificação de divergências.
-   Alertas de estoque mínimo e validade.

Utilizar estados e armazenamento local quando necessário para preservar
os dados simulados durante a utilização do protótipo.

As operações deverão respeitar as regras de negócio, especialmente a
baixa de estoque somente após pagamento confirmado e finalização do
atendimento.

### 14.2 O que não faz parte desta etapa

-   Banco de dados de produção.
-   Integração real com caixa.
-   Integração com maquininhas ou bancos.
-   Autenticação real.
-   Integração financeira.
-   Infraestrutura de produção.
-   Funcionamento offline definitivo.

## 15. Dados demonstrativos

Criar dados fictícios realistas para demonstrar o funcionamento do
sistema.

**Bebidas:**

-   Cerveja em lata.
-   Refrigerante.
-   Água mineral.
-   Cachaça em garrafa.
-   Suco.

**Alimentos:**

-   Carne bovina.
-   Frango.
-   Arroz.
-   Feijão.
-   Farinha de mandioca.

Criar exemplos de produtos controlados por unidade, peso e dose, além de
lotes, datas de validade, estoque mínimo, entradas, saídas, perdas,
consumo interno e atendimentos.

Os dados e valores deverão ser identificados como demonstrativos.

## 16. Decisões pendentes

Os seguintes pontos ainda precisam ser validados com o estabelecimento.
Não devem ser tratados como decisões definitivas:

1.  Permissões específicas dos funcionários para inventário, ajustes e
    cancelamentos.
2.  Medida padrão de dose para cada bebida.
3.  Precisão de controle dos alimentos por peso.
4.  Política de cancelamento e estorno, incluindo quem poderá autorizar.
5.  Formas de pagamento definitivas.
6.  Possibilidade de pagamentos divididos.
7.  Tratamento operacional de devoluções, sobras e desperdícios.
8.  Funcionamento sem internet.
9.  Antecedência dos alertas de validade.
10. Campos obrigatórios definitivos do cadastro.
11. Controle de fornecedores, custos e preços na primeira versão.
12. Procedimento definitivo para produtos vencidos.

## 17. Próximas etapas do projeto

Após a validação desta versão dos requisitos, as próximas etapas
previstas são:

1.  Revisar e validar os requisitos com os usuários do estabelecimento.
2.  Definir as permissões e resolver as decisões pendentes prioritárias.
3.  Elaborar os casos de uso detalhados.
4.  Elaborar os fluxos principais e alternativos.
5.  Desenvolver o protótipo interativo no Lovable.
6.  Validar o protótipo com os usuários.
7.  Revisar requisitos e regras de negócio a partir do feedback.
8.  Planejar a implementação definitiva, incluindo arquitetura, banco de
    dados, testes e implantação.

------------------------------------------------------------------------

**Observação sobre o escopo:** este documento representa a versão 0.3 do
levantamento de requisitos, complementada pelas decisões tomadas até
26/11/2026. Os pontos identificados como pendentes deverão ser validados
antes de serem considerados requisitos definitivos.
