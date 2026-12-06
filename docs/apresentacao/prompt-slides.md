# Prompt: montar os slides da apresentação

Como usar: abra uma conversa nova com o Claude, **anexe os arquivos** listados em "Anexos" e cole o texto da seção "Prompt".

## Anexos

- `docs/apresentacao/notas-por-slide.md` (conteúdo e números de cada slide)
- `docs/apresentacao/prompt-diagramas.md` (slide opcional de diagramas)
- `docs/apresentacao/resultados-sessao-1.md` (tabelas completas da Sessão 1)
- Imagens em `docs/apresentacao/prints/`:
  `01-cobranca.png`, `02-modal-aproxime.png`, `03-modal-lendo.png`, `04-modal-sucesso.png`, `05-resultado.png`, `06-json-backend.png`, `07-diagnostico-topo.png`, `08-diagnostico-log-mascarado.png`, `09-erro-bandeira-elo.png`, `10-aviso-android-nfc.png`, `extra-diagnostico-mastercard-3-tentativas-transicoes.jpg`

---

## Prompt

Monte uma apresentação de slides em português do Brasil para o meu TCC: **CashTap, um SDK React Native que transforma um celular Android em leitor de cartão por aproximação (NFC/EMV)**. A apresentação tem cerca de **10 minutos**, para uma banca e colegas de TI. No meio dela faço uma demonstração ao vivo com a câmera (cobrança real com um cartão Visa); nesse momento o slide é só uma tela de transição.

**Fonte de conteúdo:** use o arquivo `notas-por-slide.md` como roteiro. Ele define os 10 slides, a mensagem de cada um, os números medidos e qual imagem vai em cada slide. Não invente números, resultados nem funcionalidades: tudo o que aparece nos slides precisa estar nos anexos. Onde as notas trazem uma "frase" do slide, use-a em destaque.

**Estrutura (10 slides + 1 opcional):**
1. Título e problema: imagem `01-cobranca.png`
2. O que o CashTap é e não é: trecho de código `await capture({ amountCents: 2500 })` e duas colunas, "faz" e "não faz"
3. Arquitetura: diagrama de camadas, desenhado como blocos empilhados, a partir da tabela das notas
4. A conversa com o cartão: as 4 etapas como linha do tempo + `03-modal-lendo.png` + comparação Visa × Mastercard em números
4b. (Opcional, marque como "apêndice") Diagramas do diálogo EMV, seguindo `prompt-diagramas.md`
5. Robustez: estados resumidos e o caso real das 3 tentativas (`extra-diagnostico-mastercard-3-tentativas-transicoes.jpg`)
6. Segurança do dado: `08-diagnostico-log-mascarado.png` em destaque, `05-resultado.png` menor; inclua a ressalva sobre o driver NFC
7. **Demo ao vivo:** slide de transição, só o título "Demo ao vivo" e o subtítulo "uma cobrança real, na câmera"
8. Resultados (Sessão 1, preliminar): tabela Visa × Mastercard × Total e um gráfico de barras simples da mediana e do p90 do `t_ciclo` por bandeira, com a linha de referência de 1 s (H2). Deixe explícito "n = 10 por bandeira, preliminar"
9. O que o hardware real ensinou: 4 a 5 achados curtos, com `10-aviso-android-nfc.png` e `09-erro-bandeira-elo.png`
10. Limitações e próximos passos: `06-json-backend.png` ("o que falta neste JSON para autorizar") e a lista de próximos passos

**Estilo visual:**
- Tema escuro alinhado ao app: fundo `#0D0A1F`, roxo principal `#7C4DFF`, roxo claro `#B79CFF`, texto `#F5F2FF`, texto secundário `#B9B0DA`, verde `#3DDC97` (sucesso), âmbar `#FFC46B` (limitação), vermelho `#FF7A8C` (erro).
- Fonte sans-serif; código, comandos e códigos EMV em monoespaçada.
- Prints de celular sempre em pé, com cantos arredondados e sombra suave; no máximo dois prints por slide.
- Pouco texto: no máximo 5 tópicos por slide, frases curtas. O detalhe vai para as **notas do apresentador** de cada slide, escritas a partir de `notas-por-slide.md`.
- Sem logotipos de Visa, Mastercard ou Elo: use só o nome das bandeiras em texto.
- Nenhum número de cartão além dos já mascarados nos prints.

**Tempo:** indique nas notas de cada slide o tempo previsto (o total fica em ~10 min).

Entregue a apresentação pronta para baixar e, ao final, um resumo de uma linha por slide para eu conferir.
