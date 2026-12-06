# Apresentação CashTap: roteiro (em construção)

Duração alvo: cerca de 10 min. Formato: slides e, no meio, uma cobrança ao vivo com a câmera mostrando o celular e o cartão (a tela do celular não é espelhada).

Status do material: ✅ coletado · ⏳ a coletar · 📝 texto pronto

| # | Slide | Tempo | Mensagem principal | Material |
|---|---|---|---|---|
| 1 | Título e problema | 0:30 | Celular Android como leitor de cartão por aproximação, sem maquininha | 📝 · ✅ `01-cobranca.png` |
| 2 | O que o CashTap é (e não é) | 1:00 | O app informa o valor e chama `capture()`; o SDK conduz tudo e devolve os dados. Não autoriza pagamento | 📝 |
| 3 | Arquitetura em camadas | 1:00 | UI → máquina de estados (TS) → ponte → sessão NFC → diálogo EMV (Kotlin puro) | 📝 diagrama a desenhar |
| 4 | A conversa com o cartão | 1:30 | PPSE → SELECT AID → GPO → READ RECORD; Visa e Mastercard reais respondem diferente | ✅ exports Visa/Mastercard · ✅ `08-diagnostico-log-mascarado.png` · ✅ `03-modal-lendo.png` (barra = etapas) |
| 5 | Robustez: estados, timeout e retentativa | 1:00 | Cartão afastado vira retentativa automática; caso real com 3 tentativas | ✅ `extra-diagnostico-mastercard-3-tentativas-transicoes.jpg` · ✅ `07-diagnostico-topo.png` |
| 6 | Segurança do dado | 1:00 | Mascaramento na origem, allowlist, sem rede, sem persistência | ✅ `08-diagnostico-log-mascarado.png` · ✅ `05-resultado.png` · ✅ `04-modal-sucesso.png` |
| 7 | **Demo ao vivo** | 2:00 | Uma cobrança real na câmera | ✅ vídeo reserva `video/demo-visa-cortado.mp4` (Visa, R$ 25,00, 197 ms) e `video/demo-mastercard-128.mp4` · ✅ `02`–`05` |
| 8 | Resultados medidos | 1:00 | Tempos e taxa de sucesso da Sessão 1 (preliminar) | ✅ `resultados-sessao-1.md` · CSVs em `docs/ensaios/dados/` |
| 9 | O que o hardware real ensinou | 0:45 | Achados que nenhum teste unitário mostraria | 📝 · ✅ `10-aviso-android-nfc.png` (DT-14) · ✅ `09-erro-bandeira-elo.png` (DT-10) |
| 10 | Limitações e próximos passos | 0:45 | Do leitor à autorização real | 📝 `docs/debitos-tecnicos.md` · ✅ `06-json-backend.png` (sem criptograma) |

## Números já medidos (validação, 2026-11-23/24)

| Leitura | PPSE | AID | GPO | READ | Ciclo (`t_ciclo`) | Observação |
|---|---|---|---|---|---|---|
| Visa físico | 27 ms | 23 ms | 75 ms | 0 ms | 194 ms | Dados vêm no GPO; criptograma "sim" (ARQC) |
| Mastercard físico | 27 ms | 18 ms | 25 ms | 116 ms (5 registros) | 228 ms | Criptograma "não" (gerado só no GENERATE AC) |
| Apple Pay (Visa) | 17 ms | 24 ms | 59 ms | 24 ms | ~220 ms | Devolve o token (DPAN), não o cartão |

Limite da hipótese H2: mediana de `t_ciclo` abaixo de 1 s.

## Demo ao vivo: plano

A preencher na etapa da demo: valor, cartão, falas, plano B (vídeo gravado com `adb shell screenrecord`).
