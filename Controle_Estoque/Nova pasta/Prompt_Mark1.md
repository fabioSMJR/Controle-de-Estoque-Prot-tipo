# RECANTO NORDESTINO — SISTEMA DE CONTROLE DE ESTOQUE E VENDAS

Desenvolva uma aplicação web completa, responsiva e interativa para gerenciamento de estoque e atendimentos de um bar e restaurante familiar chamado **Recanto Nordestino**.

Este projeto é um protótipo funcional para apresentação acadêmica. Todas as funcionalidades principais devem funcionar com dados demonstrativos, sem depender de serviços externos.

**IMPORTANTE: priorize a implementação completa das funcionalidades descritas. Não entregue apenas uma landing page, um dashboard ilustrativo ou telas estáticas. O usuário deve conseguir navegar, cadastrar, editar, consultar, registrar operações e observar os resultados refletidos nas demais telas.**

---

# 1. OBJETIVO DO SISTEMA

Centralizar o gerenciamento de produtos, estoque, entradas, saídas, vendas, atendimentos por comanda, perdas, consumo interno e inventários.

O sistema deve ajudar a identificar:
- Produtos disponíveis e quantidades em estoque.
- Produtos com estoque baixo.
- Produtos próximos do vencimento ou vencidos.
- Entradas e saídas realizadas.
- Vendas e atendimentos em andamento.
- Perdas e consumo interno.
- Divergências entre estoque registrado e estoque físico.

O sistema será utilizado por dois perfis demonstrativos: proprietário e funcionário.

# 2. RESTRIÇÕES TÉCNICAS IMPORTANTES

- Desenvolver uma aplicação web em React, TypeScript e Tailwind CSS, utilizando componentes organizados e reutilizáveis.
- Utilizar os recursos e bibliotecas compatíveis com o ambiente padrão do Lovable.
- Não implementar banco de dados nesta etapa.
- Não conectar Supabase ou qualquer outro serviço de banco de dados.
- Não implementar autenticação real.
- Não implementar integração com caixa, maquininhas, bancos ou serviços financeiros.
- Não implementar infraestrutura de produção.
- Utilizar dados fictícios e armazenamento local do navegador (`localStorage`) para manter as operações demonstrativas após atualização da página.
- Organizar os dados e as regras de negócio de maneira centralizada para evitar inconsistências entre telas.
- Utilizar formatação brasileira: moeda em R$, datas em DD/MM/AAAA e números no padrão brasileiro.
- Não criar botões sem funcionalidade. Todas as ações apresentadas devem executar uma operação, abrir um formulário ou apresentar uma resposta adequada.
- Não utilizar dados aleatórios a cada atualização. Criar uma base inicial coerente e persistente.
- Apresentar claramente que os dados são demonstrativos.

# 3. IDENTIDADE VISUAL

Criar uma identidade visual própria para o Recanto Nordestino.

**Conceito:** combinar a cultura nordestina, a atmosfera acolhedora de um bar regional e a aparência de um sistema administrativo moderno.

A aplicação não deve parecer um ERP genérico.

## Paleta de cores

- Marrom-escuro: #5A321C
- Marrom-madeira: #8B4513
- Laranja queimado: #D2691E
- Amarelo-ouro: #E9C46A
- Bege-claro: #F5F1E6
- Grafite: #2E2E2E
- Verde discreto para indicadores positivos.
- Vermelho discreto para alertas e situações críticas.

## Elementos visuais

Utilizar referências visuais à cultura nordestina:
- Madeira e texturas naturais.
- Cactos e mandacarus.
- Xilogravura e ilustrações regionais.
- Elementos inspirados no sertão.
- Detalhes artesanais e referências à culinária regional.

Utilizar esses elementos principalmente na identidade da marca, login demonstrativo, cabeçalho e detalhes decorativos.

Não sobrecarregar as telas operacionais com texturas e ilustrações.

## Interface

- Navegação lateral fixa no desktop.
- Menu adaptável para dispositivos móveis.
- Cards organizados e discretos.
- Tabelas limpas e legíveis.
- Ícones intuitivos.
- Hierarquia visual clara.
- Tipografia profissional e confortável.
- Espaçamento consistente.
- Modais e formulários bem organizados.
- Feedback visual para ações concluídas, erros e alertas.

A interface deve ser moderna, acolhedora e profissional.

# 4. ESTRUTURA DE NAVEGAÇÃO

Criar as seguintes seções:

1. Dashboard
2. Atendimentos
3. Produtos
4. Estoque
5. Entradas
6. Movimentações
7. Inventário
8. Validades e lotes
9. Relatórios
10. Usuários
11. Configurações

Todas as seções devem possuir navegação funcional.

# 5. DASHBOARD

Criar um painel administrativo com:

- Quantidade de atendimentos abertos.
- Atendimentos aguardando pagamento.
- Vendas do dia.
- Quantidade de produtos cadastrados.
- Produtos com estoque baixo.
- Produtos próximos do vencimento.
- Gráfico de vendas dos últimos sete dias.
- Gráfico ou resumo das movimentações.
- Lista de movimentações recentes.
- Alertas importantes.

Os indicadores devem refletir os dados existentes no protótipo e ser atualizados após as operações.

Permitir navegar dos indicadores para as respectivas telas.

# 6. PRODUTOS

Criar uma tela de gerenciamento de produtos.

Cada produto deverá possuir:
- Nome.
- Categoria: Bebidas ou Alimentos.
- Unidade de controle.
- Quantidade atual.
- Estoque mínimo.
- Situação: ativo ou inativo.
- Informações de controle específicas, quando aplicáveis.

Permitir:
- Cadastrar produtos.
- Editar produtos.
- Desativar produtos.
- Consultar detalhes.
- Pesquisar pelo nome.
- Filtrar por categoria e situação.
- Visualizar quantidade e estoque mínimo.

Somente o perfil demonstrativo de proprietário poderá cadastrar, editar ou desativar produtos.

A desativação não deverá apagar o histórico de movimentações.

## Tipos de controle

Permitir trabalhar com:
- Unidade.
- Peso, em kg ou g.
- Volume, em ml ou litros.
- Bebidas controladas por garrafa e vendidas em doses.

Não inventar medidas definitivas para os produtos. Utilizar valores demonstrativos configuráveis.

# 7. ENTRADAS DE ESTOQUE

Criar formulário para registrar recebimentos de produtos.

Campos:
- Produto.
- Quantidade.
- Unidade de compra.
- Conversão de embalagem, quando aplicável.
- Data da entrada.
- Lote.
- Data de validade, quando aplicável.
- Responsável pelo registro.

Exemplo de conversão:

Produto: refrigerante em lata.
Embalagem: caixa com 12 unidades.
Entrada: 3 caixas.
Quantidade adicionada ao estoque: 36 unidades.

Após confirmar a entrada:
- Atualizar o saldo do produto.
- Registrar o lote e sua validade.
- Criar uma movimentação no histórico.
- Atualizar os indicadores do dashboard.

# 8. ESTOQUE

Criar uma tela central de consulta de estoque.

Apresentar:
- Produto.
- Categoria.
- Quantidade disponível.
- Unidade de controle.
- Estoque mínimo.
- Situação.
- Próxima validade, quando aplicável.

Permitir pesquisa, filtros e acesso aos detalhes.

Apresentar indicadores visuais:
- Estoque normal.
- Estoque baixo.
- Estoque crítico.
- Produto vencido.

Gerar alerta quando o saldo for igual ou inferior ao estoque mínimo configurado.

# 9. MOVIMENTAÇÕES

Criar histórico de todas as entradas e saídas.

Tipos de movimentação:
- Entrada.
- Venda.
- Perda.
- Consumo interno.
- Ajuste de inventário.

Apresentar:
- Produto.
- Tipo de movimentação.
- Quantidade.
- Data e horário.
- Responsável.
- Motivo ou observação, quando aplicável.
- Atendimento relacionado, quando for uma venda.

Permitir pesquisar e filtrar por produto, tipo, período e responsável.

Preservar o histórico das operações.

# 10. CONTROLE DE BEBIDAS POR DOSE

Não cadastrar cada dose como um produto independente.

O estoque deverá controlar a garrafa e seu volume restante.

Exemplo demonstrativo:
- Produto: Cachaça.
- Capacidade da garrafa: 1.000 ml.
- Dose padrão: 50 ml.
- Consumo: 4 doses.
- Volume consumido: 200 ml.
- Volume restante: 800 ml.

Permitir:
- Configurar capacidade da garrafa.
- Configurar medida padrão da dose.
- Registrar vendas por dose.
- Converter automaticamente as doses em volume consumido.
- Atualizar o volume restante após a finalização do atendimento.
- Trabalhar com garrafas parcialmente consumidas.

A conversão deverá ser realizada automaticamente e refletida no estoque.

# 11. LOTES E VALIDADES

Criar uma tela específica para controle de lotes.

Cada lote deverá possuir:
- Produto.
- Identificação do lote.
- Quantidade.
- Data de entrada.
- Data de validade.

Um mesmo produto poderá possuir vários lotes.

Apresentar:
- Produtos dentro do prazo.
- Produtos próximos do vencimento.
- Produtos vencidos.

Utilizar a regra FEFO: priorizar a utilização dos lotes válidos com vencimento mais próximo.

Produtos vencidos devem ser sinalizados e não tratados como disponíveis para venda normal.

Não inventar uma política definitiva de descarte de produtos vencidos.

# 12. ATENDIMENTOS E COMANDAS

Esta é uma das funcionalidades centrais do sistema.

O estabelecimento utiliza comandas físicas entregues aos clientes.

O sistema deverá permitir identificar cada atendimento pelo número da comanda física ou pelo nome do cliente.

Cada atendimento deverá possuir:
- Identificador próprio.
- Número da comanda, quando utilizado.
- Nome do cliente, quando informado.
- Funcionário responsável.
- Data e horário.
- Produtos consumidos.
- Quantidades.
- Valores unitários.
- Valor total.
- Status.

## Abertura

Permitir abrir um novo atendimento informando:
- Número da comanda física ou nome do cliente.
- Funcionário responsável.

O atendimento deverá ser criado com status Aberto.

## Inclusão e alteração de itens

Enquanto o atendimento estiver aberto, permitir:
- Adicionar produtos.
- Informar quantidades.
- Alterar quantidades.
- Remover itens.
- Consultar o subtotal.
- Atualizar o total automaticamente.

Permitir pesquisar produtos e adicioná-los facilmente.

## Estados dos atendimentos

Utilizar os seguintes estados:

- Aberto: consumo em andamento; novos produtos podem ser adicionados.
- Aguardando pagamento: consumo encerrado e conta calculada, aguardando confirmação do recebimento.
- Finalizado: pagamento confirmado, atendimento encerrado e movimentações processadas.
- Cancelado: atendimento encerrado por cancelamento, com motivo registrado.

Criar filtros para consultar atendimentos por status.

## Regra fundamental de estoque

Atendimentos abertos não reservam nem descontam quantidades do estoque.

Atendimentos aguardando pagamento também não realizam baixa definitiva.

A baixa definitiva deverá acontecer somente após a confirmação do pagamento e a finalização do atendimento.

# 13. FECHAMENTO E PAGAMENTO

Ao solicitar o fechamento de um atendimento, apresentar:
- Produtos consumidos.
- Quantidades.
- Valores unitários.
- Subtotal.
- Total a pagar.

Permitir registrar uma forma de pagamento demonstrativa, por exemplo:
- Dinheiro.
- Pix.
- Cartão de débito.
- Cartão de crédito.

Essas opções são apenas demonstrativas e deverão ser configuráveis no protótipo.

Permitir informar:
- Forma de pagamento.
- Valor recebido, quando aplicável.
- Troco, quando aplicável.

Não realizar qualquer integração financeira real.

Após a confirmação do recebimento:
1. Registrar o pagamento.
2. Finalizar o atendimento.
3. Processar as saídas correspondentes.
4. Atualizar o estoque.
5. Registrar as movimentações.
6. Atualizar os indicadores do dashboard.

A baixa deverá acontecer apenas uma vez.

Não permitir que o mesmo atendimento gere movimentações duplicadas.

# 14. DIVERGÊNCIAS DE ESTOQUE NA VENDA

Caso o estoque registrado seja insuficiente para um produto que já foi efetivamente consumido:

- Não apagar o item da venda.
- Não rejeitar o consumo realizado.
- Preservar o atendimento e o pagamento.
- Registrar a saída correspondente.
- Sinalizar a divergência.
- Disponibilizar a ocorrência para análise e regularização por ajuste autorizado.

O sistema deverá deixar claro que o consumo ocorreu, mas o saldo registrado apresentava uma inconsistência.

# 15. CANCELAMENTOS E CORREÇÕES

Permitir cancelar atendimentos abertos sem realizar baixa de estoque.

Exigir motivo do cancelamento.

Para atendimentos finalizados, apresentar procedimento demonstrativo de cancelamento ou estorno, preservando o histórico e registrando as movimentações correspondentes.

Não apagar registros históricos.

As permissões definitivas de cancelamento e estorno ainda não foram definidas. Representar essas operações de maneira demonstrativa, sem estabelecer regras definitivas não aprovadas.

# 16. PERDAS E CONSUMO INTERNO

Criar formulários separados para:

**Registro de perdas**
- Produto.
- Quantidade.
- Motivo.
- Data.
- Responsável.

**Registro de consumo interno**
- Produto.
- Quantidade.
- Data.
- Responsável.
- Observação.

As duas operações deverão:
- Atualizar o estoque.
- Criar movimentação.
- Aparecer no histórico.
- Ser diferenciadas das vendas.

Verificar o saldo disponível antes de registrar essas saídas. Caso exista divergência, sinalizar para análise.

# 17. INVENTÁRIO FÍSICO

Criar uma área para conferência periódica do estoque.

Fluxo:
1. Iniciar novo inventário.
2. Apresentar os produtos cadastrados.
3. Informar as quantidades encontradas fisicamente.
4. Comparar o estoque físico com o saldo registrado.
5. Apresentar diferenças.
6. Permitir analisar as divergências.
7. Permitir simular a confirmação de ajustes por usuário autorizado.
8. Registrar o resultado no histórico.

Exibir:
- Quantidade registrada.
- Quantidade física.
- Diferença.
- Situação.

Não realizar ajustes automaticamente antes da confirmação.

Manter histórico dos inventários realizados, com data e responsável.

# 18. RELATÓRIOS

Criar uma seção com relatórios demonstrativos de:
- Entradas.
- Saídas.
- Vendas.
- Perdas.
- Consumo interno.
- Ajustes.
- Inventários.
- Produtos com estoque baixo.
- Produtos próximos do vencimento.

Permitir filtros por período e categoria.

Utilizar tabelas e gráficos quando ajudarem na compreensão.

Os relatórios devem refletir os dados atuais do protótipo.

# 19. USUÁRIOS E PERMISSÕES DEMONSTRATIVAS

Criar uma tela de usuários com exemplos de:
- Proprietário.
- Funcionários.

Não implementar autenticação real.

Criar uma forma simples de alternar entre os perfis demonstrativos para apresentação do protótipo.

O proprietário deverá ter acesso às funções administrativas e ao cadastro de produtos.

O funcionário deverá ter acesso às operações cotidianas conforme as permissões demonstrativas.

Não inventar permissões definitivas para operações que ainda estão pendentes de validação.

Toda operação deverá identificar um responsável demonstrativo.

# 20. CONFIGURAÇÕES

Criar tela para configurações demonstrativas:
- Dados do estabelecimento.
- Categorias.
- Estoque mínimo.
- Unidades de controle.
- Medidas de doses.
- Formas de pagamento demonstrativas.

Não implementar configurações técnicas de infraestrutura.

# 21. DADOS DEMONSTRATIVOS

Criar uma base inicial realista e coerente.

Utilizar produtos como:

**Bebidas**
- Cerveja em lata.
- Refrigerante.
- Água mineral.
- Cachaça em garrafa.
- Suco.

**Alimentos**
- Carne bovina.
- Frango.
- Arroz.
- Feijão.
- Farinha de mandioca.

Criar produtos com:
- Controle por unidade.
- Controle por peso.
- Controle por volume.
- Venda por dose.

Criar também:
- Lotes diferentes.
- Datas de validade.
- Estoques mínimos.
- Entradas.
- Saídas.
- Perdas.
- Consumo interno.
- Atendimentos abertos.
- Atendimentos aguardando pagamento.
- Atendimentos finalizados.

Os dados devem ser coerentes entre si. Os saldos apresentados devem corresponder às movimentações demonstrativas.

Identificar os valores como dados fictícios.

# 22. EXPERIÊNCIA DE USO E RESPONSIVIDADE

A aplicação deverá funcionar adequadamente em:
- Computadores.
- Tablets.
- Celulares.

No computador, priorizar a navegação lateral e tabelas organizadas.

Em dispositivos móveis, adaptar o menu, os formulários, os cards e as tabelas para facilitar o uso.

Criar estados vazios, mensagens de confirmação, mensagens de erro, alertas e feedback visual.

Não utilizar botões decorativos sem ação.

# 23. CRITÉRIOS DE ACEITAÇÃO DO PROTÓTIPO

Considerar o protótipo concluído quando for possível demonstrar os seguintes cenários:

1. Navegar entre todas as seções.
2. Cadastrar um produto e encontrá-lo na listagem.
3. Editar e desativar um produto.
4. Registrar uma entrada e visualizar o saldo atualizado.
5. Registrar uma perda e observar a redução do estoque.
6. Registrar consumo interno e diferenciá-lo de uma venda.
7. Abrir um atendimento utilizando uma comanda física.
8. Adicionar produtos ao atendimento.
9. Alterar e remover itens enquanto estiver aberto.
10. Fechar a conta e visualizar o total.
11. Registrar o pagamento e finalizar o atendimento.
12. Verificar que a baixa de estoque ocorreu somente após a finalização.
13. Confirmar que a baixa não ocorre duas vezes.
14. Registrar consumo de bebida por dose e visualizar a conversão de volume.
15. Realizar um inventário e identificar divergências.
16. Consultar lotes e produtos próximos do vencimento.
17. Consultar o histórico de movimentações.
18. Visualizar os indicadores atualizados no dashboard.
19. Atualizar a página e verificar a persistência dos dados demonstrativos.

# 24. ORIENTAÇÕES FINAIS DE IMPLEMENTAÇÃO

Construa o sistema como uma aplicação única e integrada.

Priorize:
1. Funcionalidade real das interações.
2. Coerência dos dados entre módulos.
3. Respeito às regras de negócio.
4. Identidade visual profissional.
5. Responsividade.
6. Organização do código.

Não reduza o projeto a um conjunto de telas estáticas.

Não implemente banco de dados, Supabase, autenticação real ou integrações externas.

Não invente decisões para os pontos que ainda estão pendentes.

Utilize dados locais demonstrativos e mantenha as operações consistentes entre as telas.

Ao concluir, revise a navegação, os formulários, os cálculos, as movimentações, os estados dos atendimentos e a atualização dos saldos.

**O resultado esperado é um protótipo funcional, navegável e visualmente consistente do Sistema de Controle de Estoque e Vendas do Recanto Nordestino, pronto para demonstração acadêmica.**