# Integração Capítulo 11 v2.2 → RKBS RC1

## Veredito

**Bloqueado:** o RC1 consolidado foi recebido e versionado; o **Capítulo 11 v2.2** não foi anexado a esta execução. Sem esse artefato, a integração normativa não pode ser concluída sem reinventar texto — o que violaria a própria prática documental que esta tarefa exige preservar.

## Anexos recebidos nesta execução

| Arquivo | Uso |
|---|---|
| `REVALIDDA_Knowledge_Base_Specification_v2.0_RC1.pdf` | Fonte de verdade consolidada (83 páginas) — **OK** |
| `PROMPT_Cursor_Etapa5_0_Infraestrutura.pdf` | Prompt da Etapa 5.0 (infraestrutura) — **fora do escopo** desta integração |

## Artefato em falta (obrigatório)

Anexo necessário para desbloquear:

- Capítulo 11 v2.2 (PDF, DOCX ou Markdown canônico), incluindo a regra **RKBS-11.13.8** (Editorial Score auditável / breakdown por critério) e a tabela de exemplo 94/100.

## Inventário do RC1 (baseline)

| Item | Valor atual |
|---|---|
| Versão | 2.0.0 — RC1 |
| Capítulos normativos | 10 (sem Capítulo 11) |
| Apêndices | A–O (15) |
| Documentos complementares | MDS, AIPS, MS |
| Total de regras | 360 |
| Páginas | 83 |
| Fim do Cap. 10 | p. 43 (`— End of Chapter 10 —`) |
| Início dos Appendices | p. 44 (`Engineering Appendices`) |

## Sequência aprovada (a executar assim que o Cap. 11 v2.2 chegar)

1. **Não alterar** o conteúdo normativo do Capítulo 11 v2.2 (congelado).
2. Inserir o Cap. 11 v2.2 **entre** o fim do Cap. 10 e `Engineering Appendices`.
3. Atualizar mecanicamente (sem reescrever Caps. 1–10):
   - capa / Document Control / Revision History (nova baseline, ex.: RC1 v2.1);
   - TOC;
   - referências “Chapters 1–10” que passam a incluir o Cap. 11 (ex.: RKBS-10.13.1, RKBS-10.17.1), só onde a inclusão do capítulo o exige;
   - Compliance Matrix;
   - Rule Index (faixa RKBS-11.* + contagem);
   - List of Tables / Figures (se o Cap. 11 adicionar);
   - Document Statistics;
   - List of Normative Documents (escopo “Chapters 1–11” se aplicável).
4. Congelar a especificação na nova baseline.

## Artefatos preparados neste branch

- `docs/rkbs/REVALIDDA_Knowledge_Base_Specification_v2.0_RC1.pdf` — PDF original
- `docs/rkbs/source/RKBS_v2.0_RC1.md` — extração textual página-a-página para edição cirúrgica
- `docs/rkbs/INTEGRATION_CHECKLIST.md` — checklist operacional de updates

## Próximo input do usuário

Anexar o **Capítulo 11 v2.2** (arquivo canônico). Com isso, a integração prossegue sem reescrever o restante do RC1.
