# Levantamento de Requisitos — Sistema de Controle de Estoque do Recanto Nordestino

**Versão:** 0.2 — Levantamento preliminar  
**Etapa:** Engenharia de Requisitos

## 1. Contextualização do projeto

O Recanto Nordestino é um estabelecimento do ramo de alimentos e bebidas que comercializa produtos e oferece refeições e bebidas aos clientes.

Atualmente, o controle de estoque é realizado por meio de anotações em cadernos e, em alguns casos, pela memória dos responsáveis. As vendas também são registradas manualmente, pois o estabelecimento ainda não possui um sistema de caixa informatizado.

Essa forma de controle dificulta o acompanhamento das entradas e saídas, favorece a ocorrência de perdas, dificulta a identificação de produtos em falta e torna o acompanhamento das validades menos eficiente.

As compras são realizadas pelo proprietário junto à distribuidora. O estabelecimento pretende informatizar inicialmente o controle de estoque e, futuramente, implementar um sistema de caixa integrado.

## 2. Problema identificado

A ausência de um sistema informatizado de controle de estoque dificulta a organização e a rastreabilidade das movimentações de produtos, podendo ocasionar desperdícios, falta de mercadorias, divergências entre o estoque registrado e o estoque físico e dificuldades no controle de produtos perecíveis.

## 3. Objetivo geral

Desenvolver um sistema informatizado de controle de estoque para o Recanto Nordestino, visando organizar as movimentações de produtos, reduzir perdas, acompanhar validades, identificar necessidades de reposição e facilitar a gestão do estabelecimento.

## 4. Objetivos específicos

- Cadastrar e consultar produtos e categorias.
- Registrar entradas e saídas de estoque.
- Controlar quantidades e lotes com suas respectivas validades.
- Definir quantidades mínimas para reposição.
- Registrar vendas, perdas e consumo interno separadamente.
- Conferir o consumo registrado e identificar divergências no estoque.
- Controlar o acesso de proprietários e funcionários por meio de permissões.
- Compartilhar os dados entre computadores e celulares.
- Preparar o sistema para uma futura integração com um módulo de caixa e vendas.

## 5. Informações obtidas nas entrevistas

### 5.1. Organização e utilização do estoque

- O controle de estoque é realizado manualmente, por anotações ou pela memória.
- O proprietário e os funcionários participam do controle do estoque.
- As categorias inicialmente identificadas são bebidas e alimentos.
- O sistema deverá controlar entradas e saídas de produtos.
- Será necessário acompanhar as validades dos produtos que possuírem prazo de validade.
- Mais de uma pessoa utilizará o sistema.
- A prioridade do negócio é reduzir faltas de produtos e desperdícios.

### 5.2. Compras e recebimento

- O proprietário é responsável por realizar as compras junto à distribuidora.
- O sistema deverá permitir registrar os produtos efetivamente recebidos.
- Produtos comprados em caixas deverão ser convertidos para suas unidades de controle.
- O responsável pelo registro e pela conferência do recebimento ainda precisa ser definido.

### 5.3. Vendas e consumo

- Atualmente, as vendas são registradas manualmente.
- O estabelecimento ainda não possui sistema de caixa.
- Existe a intenção de implementar um sistema de caixa no futuro.
- O consumo de estoque poderá ser registrado ao final do período.
- O fechamento deverá permitir registrar as vendas e conferir o consumo total.
- Perdas e consumo interno deverão ser registrados separadamente das vendas.
- Uma pessoa responsável deverá conferir o fechamento.

### 5.4. Produtos e unidades de controle

- O estoque deverá trabalhar com unidades e quantidades.
- Há bebidas vendidas por unidade e por dose ou porção.
- Há alimentos controlados por unidade e por peso.
- Produtos vendidos em doses deverão utilizar uma conversão padrão definida para cada bebida aplicável.
- Os lotes deverão ser controlados separadamente.
- Quando houver mais de um lote disponível, deverá ser priorizado o lote válido com vencimento mais próximo.

### 5.5. Acesso e conectividade

- O sistema deverá ser acessível por computadores e celulares.
- Proprietário e funcionários terão permissões diferentes.
- A internet estará disponível na maior parte do tempo.
- A necessidade de funcionamento sem conexão ainda precisa ser definida.

## 6. Requisitos funcionais preliminares

**RF-001 — Cadastro de produtos:** permitir cadastrar produtos com nome, categoria, unidade de controle e demais informações que forem definidas.

**RF-002 — Consulta de produtos:** apresentar os produtos cadastrados e permitir pesquisa por critérios como nome e categoria.

**RF-003 — Edição e desativação:** permitir corrigir informações e desativar produtos sem apagar indevidamente o histórico de movimentações.

**RF-004 — Registro de entradas:** permitir registrar o recebimento de produtos, suas quantidades, datas e informações de lotes e validades, quando aplicáveis.

**RF-005 — Conversão de embalagens:** permitir converter embalagens de compra, como caixas, para as unidades utilizadas no controle do estoque.

**RF-006 — Registro de saídas:** registrar as saídas de produtos, identificando seu tipo e motivo.

**RF-007 — Controle de lotes:** controlar separadamente os lotes de um produto, incluindo quantidade e data de validade quando aplicável.

**RF-008 — Consulta de saldo e histórico:** apresentar o saldo atual e o histórico de movimentações de cada produto.

**RF-009 — Registro de vendas:** permitir registrar manualmente as vendas e consolidar os produtos vendidos para o fechamento do período.

**RF-010 — Conferência de consumo:** permitir comparar as quantidades esperadas com o consumo apurado e apresentar divergências.

**RF-011 — Registro de perdas:** permitir registrar perdas de produtos, com quantidade e motivo.

**RF-012 — Registro de consumo interno:** permitir registrar produtos utilizados internamente pelo estabelecimento, separadamente das vendas e perdas.

**RF-013 — Ajuste de estoque:** permitir registrar divergências, justificativas e ajustes autorizados, preservando o histórico.

**RF-014 — Estoque mínimo:** permitir definir uma quantidade mínima para cada produto e sinalizar quando o saldo atingir ou ficar abaixo desse limite.

**RF-015 — Alertas de validade:** identificar lotes próximos do vencimento e lotes vencidos.

**RF-016 — Autenticação:** permitir acesso por credenciais individuais.

**RF-017 — Controle de permissões:** restringir funcionalidades conforme o perfil do usuário.

**RF-018 — Acesso multiplataforma:** permitir utilizar o sistema por computadores e celulares, com dados compartilhados.

**RF-019 — Evolução para o caixa:** preparar a solução para receber futuramente um módulo de vendas integrado ao estoque.

## 7. Regras de negócio preliminares

**RN-001 — Controle de saldo:** uma saída não deverá ser concluída quando a quantidade solicitada exceder o saldo disponível, conforme a política inicial proposta de impedir estoque negativo.

**RN-002 — Controle de lotes:** cada lote deverá manter sua própria quantidade e validade, quando aplicável.

**RN-003 — Conversão de embalagens:** cada produto comprado em embalagem diferente de sua unidade de controle deverá possuir uma conversão definida.

**RN-004 — Conversão de doses:** bebidas servidas em doses deverão possuir uma medida padrão de dose e uma quantidade de referência por garrafa.

**RN-005 — Tipos de saída:** as saídas deverão ser identificadas, no mínimo, como venda, perda, consumo interno ou ajuste de inventário.

**RN-006 — Registro de vendas:** as vendas registradas deverão alimentar o cálculo do consumo esperado, evitando duplicidade de movimentações.

**RN-007 — Fechamento:** cada fechamento deverá identificar o período e o responsável pela conferência.

**RN-008 — Divergências:** diferenças entre o consumo esperado e o apurado deverão ser apresentadas para análise, sem classificação automática de sua causa.

**RN-009 — Autorização de ajustes:** ajustes de estoque deverão exigir justificativa e autorização de usuário com permissão adequada.

**RN-010 — Validade:** deverá ser priorizado o lote válido com vencimento mais próximo. A política definitiva para lotes vencidos precisa ser confirmada.

**RN-011 — Estoque mínimo:** o sistema deverá sinalizar produtos cujo saldo seja menor ou igual ao mínimo configurado.

**RN-012 — Histórico:** correções e ajustes deverão preservar os registros anteriores e identificar o responsável pela alteração.

**RN-013 — Permissões:** cada usuário somente poderá executar operações autorizadas para seu perfil.

**RN-014 — Integridade das movimentações:** as operações deverão manter o saldo consistente, inclusive quando houver mais de um usuário realizando movimentações.

## 8. Requisitos não funcionais preliminares

**RNF-001 — Usabilidade:** a interface deverá ser compreensível e prática para os funcionários e o proprietário.

**RNF-002 — Compatibilidade:** a interface deverá se adaptar a computadores e celulares.

**RNF-003 — Segurança:** o acesso deverá ser autenticado e as permissões deverão ser verificadas pelo sistema.

**RNF-004 — Compartilhamento:** os dados deverão ser centralizados e acessíveis pelos usuários autorizados.

**RNF-005 — Persistência:** os registros deverão permanecer salvos após o encerramento da sessão.

**RNF-006 — Integridade:** o sistema deverá tratar operações simultâneas sem produzir saldos inconsistentes.

**RNF-007 — Recuperação:** deverão ser definidos procedimentos de backup e restauração dos dados.

**RNF-008 — Conectividade:** o comportamento em caso de indisponibilidade da internet deverá ser especificado e testado.

## 9. Decisões pendentes

1. Definir se o fechamento será diário, por turno ou por outro período.
2. Definir como as vendas serão anotadas e lançadas no sistema.
3. Definir as bebidas vendidas em doses e a conversão padrão de cada uma.
4. Definir a precisão e as unidades utilizadas para produtos vendidos por peso.
5. Definir quem registrará e conferirá o recebimento das compras.
6. Definir quais operações poderão ser executadas pelos funcionários e quais serão exclusivas do proprietário.
7. Definir quem poderá autorizar ajustes de estoque.
8. Definir como serão tratados produtos vencidos, devoluções, sobras e desperdícios.
9. Definir o comportamento do sistema quando a internet estiver indisponível.
10. Definir a antecedência dos alertas de validade.
11. Definir os campos obrigatórios do cadastro de produtos.
12. Definir se será necessário registrar fornecedores, custos e preços de venda na primeira versão.
13. Definir como será feita a futura integração com o sistema de caixa.

## 10. Próximas etapas do projeto

1. Validar o levantamento com o proprietário e os funcionários.
2. Levantar produtos reais, suas unidades de compra e consumo e suas conversões.
3. Detalhar os fluxos de recebimento, venda, consumo, perdas, inventário e fechamento.
4. Priorizar os requisitos e estabelecer critérios de aceitação.
5. Criar o modelo conceitual de dados e os diagramas dos processos.
6. Elaborar protótipos das telas e validar com os usuários.
7. Definir a arquitetura e as tecnologias com base nos requisitos aprovados.
8. Planejar o desenvolvimento da primeira versão, mantendo o módulo de caixa como evolução futura.
