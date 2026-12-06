# Dados brutos dos ensaios

CSVs exportados pela tela **Ensaios** do app de exemplo, um por sessão, sem edição manual. Protocolo em [../protocolo.md](../protocolo.md).

- `sessao-<n>-<AAAA-MM-DD>-<bandeira>.csv`: exportação feita ao fim de cada bloco de uma sessão (botão **Exportar sessão N**). Pode repetir tentativas do bloco anterior; o script conta cada captura uma vez.
- `descartes.csv`: tentativas descartadas por erro de procedimento (`captura,motivo`), uma por linha. Ver "Descartes" no protocolo.

| Sessão | Data | Ordem | Aparelho / Android | Bateria | Commit do app | Cartões (bandeira, tipo) | Descartes |
|---|---|---|---|---|---|---|---|
| 1 | 2026-11-24 | Visa → Mastercard | Xiaomi 2412DPC0AG / Android 15 | 100% | `e5eb74e` (release) | Visa (multiaplicação; leu "VISA BENEFICIOS"), Mastercard (leu "Maestro", débito) | 0 |
| 2 | | Mastercard → Visa | | | | | |
| 3 | | Visa → Mastercard | | | | | |

## Observações da Sessão 1 (2026-11-24)

- O bloco Mastercard foi registrado na tela com **Sessão 2** selecionada por engano (coluna `sessao = 2` no arquivo). As tentativas foram feitas na Sessão 1, no mesmo dia e logo após o bloco Visa. O arquivo segue sem edição manual; o script só usa `sessao` no cabeçalho.
- Sem marca de fita na antena (desvio do 8.1b): a posição foi achada no teste e repetida à mão.
- `log.tag.CashTap=DEBUG` ligado no aparelho para acompanhar a trilha no logcat.
- Tentativa 16 (Mastercard, `READ_FAILED_MAX_RETRIES`): três perdas do cartão em 2,7 s, duas delas antes de qualquer resposta; o cartão já havia sido detectado pelo sistema antes do início da tentativa. Indício de cartão na borda do campo. Mantida como falha (o operador não tem certeza do erro de procedimento).
