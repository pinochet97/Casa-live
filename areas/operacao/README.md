# 🎬 Operação

**Escopo:** estúdio, hosts, agenda, fichas de produto, roteiros, execução das lives, registro, relatórios D+1, semanal e mensal, vídeos curtos (etapas E4 a E7).

**Dona:** Duda. **Regras:** `docs/20-operacao-live.md` e `docs/30-relatorios-kpis.md`.

## Dados (Drive, pasta 04 Dados e Relatórios)
| Planilha | Link | Abas |
|---|---|---|
| **Casa Live — Agenda** | [abrir](https://docs.google.com/spreadsheets/d/1tIzQX4FwfDVxR_fIYCKfoMuPAVwyNW4jKSoSYrBuwQU/edit) | Leia-me, Agenda, Grade semanal, Grade mensal, Amostras, Listas |
| **Casa Live — Registro de Lives** | [abrir](https://docs.google.com/spreadsheets/d/1r_hgNWirrSL0AUcE8nDDMRjJt9cQz9qlTftfsgfLxn4/edit) | Leia-me, Registro, Resumo por cliente, Resumo semanal, Hosts, Listas |

- O ID da live (`CL-AAAA-NNN`) nasce na Agenda e é o mesmo no Registro e na aba Comissões do Financeiro.
- Passo a passo de uso para a Duda: `areas/operacao/planilhas-passo-a-passo.md` e, no Drive, o Doc [Planilhas da Operação: passo a passo](https://docs.google.com/document/d/1U9rPaF7VP8Xg5LQNT5NjiNHf8CeRTkjeq5HBcvS2Bbw/edit) (pasta 03 Operação). Ao mudar o .md, atualizar o Doc.
- Regras técnicas (colunas "(auto)", alertas de conflito, nota para automações): `docs/20-operacao-live.md`, seção 9.

## Especialista TikTok Shop
Tudo que envolver TikTok (roteiro de live, ficha e falas de produto, vídeo curto, diagnóstico de live, relatório D+1, compliance) segue a skill `.claude/skills/tiktok-shop/SKILL.md` e as referências dela. Depois de cada live registrada, o aprendizado com números vai para `.claude/skills/tiktok-shop/referencias/aprendizados.md`.

## Como usar esta sessão
- "Montar agenda de <marca> para <mês>" → o Claude preenche as linhas na Agenda e confere os alertas.
- "Ficha do produto <X>" → envie as fotos e informações e o Claude monta o rascunho para o cliente aprovar.
- "Roteiro da live de <marca> em <data>"
- "Registrar live: <dados ou print>" → o Claude preenche o Registro e gera o relatório D+1.
- "Relatório semanal de <marca>" → o Claude usa a aba Resumo semanal.
- "Chegaram amostras da <marca>" + fotos → o Claude registra na aba Amostras.

## Pendências da área
- [ ] Conferir na primeira live os nomes reais das métricas do painel do TikTok Shop e ajustar os cabeçalhos do Registro.
- [ ] Sócios confirmarem a tolerância de atraso de 5 min para "No horário" (aba Listas do Registro, fundo amarelo).
- [x] Nome do primo do Kaio nas abas Listas: Gustavo (feito em 17/11).
- [ ] Cadastrar os clientes do teste nas abas Listas das duas planilhas, com o mesmo nome do CRM.
