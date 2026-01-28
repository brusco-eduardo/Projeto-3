# Projeto 3 — Dashboard de Vendas

> Ferramenta em Excel para organização e visualização de dados de vendas.  
> Projeto em Excel com Dashboard de vendas realizado como parte do Santander — Excel com Inteligência Artificial (2º semestre, DIO).

Índice
- [Sobre](#sobre)
- [Como funciona](#como-funciona)
- [Funcionalidades](#funcionalidades)
- [Estrutura das abas](#estrutura-das-abas)
- [Detalhes da base de dados (abas `Bases` / `Dados`)](#detalhes-da-base-de-dados-abas-bases--dados)
- [Cálculos e métricas (aba `Cálculos`)](#cálculos-e-métricas-aba-cálculos)
- [Como usar](#como-usar)
- [Contato](#contato)

## Sobre
Este projeto cria um dashboard de vendas em Excel focado na organização e visualização de dados. A ferramenta transforma dados brutos em informações visuais claras e acionáveis, permitindo análise eficaz do desempenho comercial e suporte à tomada de decisões baseada em dados. Projeto realizado como parte do Santander — Excel com Inteligência Artificial (2º semestre, DIO).

## Como funciona
A planilha centraliza registros de assinaturas/vendas na aba de base (`Bases` ou `Dados`). Tabelas dinâmicas, fórmulas e relatórios consolidados processam esses registros e exibem KPIs e visualizações no `Dashboard`. Filtros e segmentadores permitem explorar as métricas por período, produto, canal, região e tipo de assinatura.

## Funcionalidades
- Consolidação automática de vendas por produto, canal e período.  
- Cards de resumo com valores agregados por produto/add-ons.  
- Filtros e segmentadores para análise rápida.

## Estrutura das abas
- `Dashboard` — visualizações, cards de resumo, filtros laterais e gráficos.  
- `Bases` (ou `Dados`) — tabela com registros brutos de assinaturas/vendas.  
- `Cálculos` — pivôs e métricas consolidadas que alimentam o Dashboard.

## Detalhes da base de dados (abas `Bases` / `Dados`)
Colunas esperadas:
- Subscriber ID (inteiro)  
- Name (texto)  
- Plan (texto)  
- Start Date (data dd/mm/yyyy)  
- Auto Renewal (Yes/No)  
- Subscription Price (moeda)  
- Subscription Type / Tipo de Assinatura (Monthly/Annual/Quarterly / Mensal/Anual/Quadrimestral)  
- EA Play Season Pass (Yes/No) e EA Play Season Pass Price (moeda)  
- Minecraft Season Pass (Yes/No) e Minecraft Season Pass Price (moeda)  
- Coupon Value (moeda)  
- Total Value (moeda)

## Cálculos e métricas (aba `Cálculos`)
A aba `Cálculos` agrega os resultados usados pelo Dashboard por meio de tabelas dinâmicas e filtros. Principais painéis/métricas (PN1–PN4) incluem:
- PN1 — Total de vendas por tipo de assinatura (ex.: total de `Total Value` agregado e segmentado por Auto Renewal: Yes/No).  
- PN2 — Total de vendas de planos anuais, separado por auto renovação.  
- PN3 — Total de vendas do add‑on EA Play Season Pass, agregado por plano.  
- PN4 — Total de vendas do add‑on Minecraft Season Pass, agregado por plano.

## Como usar
1. Abrir o arquivo  
   - Abra a planilha no Microsoft Excel e clique em "Habilitar Edição" se solicitado.  
   - Observação: o arquivo não contém macros/VBA (não é .xlsm).

2. Inserir/atualizar dados na aba `Bases`  
   - Insira novas linhas mantendo o cabeçalho e a ordem de colunas.  
   - Preencha campos obrigatórios (Subscriber ID, Name, Start Date, Subscription Price, Subscription Type).

3. Validar os dados  
   - Verifique datas, valores e consistência dos campos obrigatórios.

4. Atualizar cálculos e Dashboard  
   - Dados → Atualizar Tudo (ou botão "Atualizar" se existir).  
   - Confira os valores em `Cálculos` e os cards/gráficos no `Dashboard`.

5. Filtrar e exportar  
   - Use os filtros/segmentadores no Dashboard para segmentar análises.  
   - Exporte visualizações como PDF (Arquivo → Salvar como → PDF) ou dados como CSV.

## Contato
- Autor: Eduardo Brusco  
- Email: eduardo.brusco@unesp.br

---
