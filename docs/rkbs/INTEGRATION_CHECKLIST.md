# Checklist — atualizações pós-inserção do Capítulo 11 v2.2

Usar somente após receber o arquivo canônico do Cap. 11 v2.2. Não inventar regras.

## A. Inserção do capítulo

- [ ] Localizar âncora: após `— End of Chapter 10 —` / antes de `Engineering Appendices`
- [ ] Colar o Cap. 11 v2.2 **integral** (sem reescrita)
- [ ] Confirmar presença de **RKBS-11.13.8** (score auditável + breakdown)
- [ ] Confirmar tabela-exemplo Editorial Score (94/100 por critério)
- [ ] Contar regras `RKBS-11.*` e tabelas/figuras novas

## B. Front matter

- [ ] Capa: “Chapters 1–10” → “Chapters 1–11”
- [ ] Version: nova baseline (ex. `2.1.0 — RC1` ou `2.0.1` / `2.1.0` oficial — seguir convenção do time)
- [ ] Document Control: versão/status
- [ ] Revision History: linha descrevendo integração do Cap. 11 v2.2 + declaração de compatibilidade
- [ ] TOC: regenerar (não editar à mão)

## C. Cross-refs mecânicas (Caps. 1–10)

Atualizar apenas menções que afirmam completude “1–10” quando passarem a estar desatualizadas, por exemplo:

- [ ] RKBS-10.13.1 (publicação consolidada Chapters 1–10)
- [ ] RKBS-10.17.1 (especificação completa Chapters 1–10)
- [ ] Qualquer “Chapters 1–10 and Engineering Appendices A–O” na capa/back matter

Não reabrir Cap. 11. Não alterar substance de Caps. 1–10 além dessas menções de escopo.

## D. Back matter

- [ ] Compliance Matrix: linha Cap. 11 + mecanismo de enforcement
- [ ] Rule Index: faixa RKBS-11.* + quantidade; total geral recalculado
- [ ] List of Tables: linha Cap. 11
- [ ] List of Figures: se houver figuras no Cap. 11
- [ ] List of Appendices: só se Cap. 11 introduzir apêndice (improvável)
- [ ] List of Normative Documents: escopo “Chapters 1–11” se o texto o referir
- [ ] Document Statistics: capítulos=11; total regras/tabelas/páginas; versão

## E. Congelamento

- [ ] Diff review: Caps. 1–10 body inalterado (exceto B/C acima)
- [ ] Cap. 11 byte-equivalente ao v2.2 de origem
- [ ] Marcar status Release Candidate / frozen baseline
- [ ] Publicar consolidado (PDF/DOCX + markdown source)
