# 💰 Financeiro

**Escopo:** custos, aportes por sócio, receitas (gestão, comissão, afiliado, multa), pagamento de vendedores de live, contas a receber, cobrança, notas, fechamento mensal, CNPJ e acordo de sócios.

**Regras:** `docs/40-financeiro-juridico.md`.

**Dados:** planilha "Casa Live — Financeiro" (Drive, pasta 05), ID `1CVGQsrUnb3zHe6a_VcUQhhQPGH2YpUlXK6iVwyhwssA`. Criada em 17/11/2026 e revista em 30/11/2026 (estrutura comercial). Ainda sem lançamentos.
Abas: Leia-me, Parâmetros, Clientes, Custos, Aportes, Reembolsos, Receitas, Comissões, Vendedores, A receber, Resultado mensal, Caixa 13 semanas, Listas. Detalhes em `docs/40-financeiro-juridico.md`, seção 5.
**Para o Claude:** a planilha está em pt_BR, então as fórmulas usam `;` como separador. As colunas automáticas (Clientes!I; Custos!J; Receitas!F, J, L; Comissões!D, G, H, I, J; Vendedores!G a O, Q e R) são fórmulas ARRAYFORMULA na linha 2: nunca escrever nelas. Lançar sempre na primeira linha vazia.

**Como lançar um custo:** escreva "paguei R$ X de <o quê> em DD/MM, <quem pagou>, <forma>". O Claude registra com ID `CST-NNN` e categoria, e atualiza o saldo de aportes.

**Como lançar uma receita:** cadastrar o cliente na aba Clientes (taxa do teste e do contrato, copiadas do CRM). Para comissão: uma linha por live na aba Comissões (ID `CL-AAAA-NNN` da Agenda), e uma linha em Receitas com Tipo = Comissão (o valor é calculado sozinho). Para gestão, afiliado ou multa: valor na coluna "Valor informado". Multa = 50% × gestão × meses restantes.

**Como lançar um vendedor de live:** a live precisa estar em Comissões. Na aba Vendedores: ID da live, nome do vendedor (cadastrado em Listas, coluna F), horas agendadas, horas feitas (Registro de Lives), se a live ficou curta por culpa do vendedor (Sim/Não) e horas extras aprovadas pela Duda. O resto é calculado.

**Rotinas:**
- **Dia 1:** apurar a comissão de cada cliente e gerar o demonstrativo.
- **Dia 5:** conferir os pagamentos recebidos e pagar os vendedores (aba Vendedores, status "A pagar").
- **Segunda:** caixa e a receber para a reunião.
