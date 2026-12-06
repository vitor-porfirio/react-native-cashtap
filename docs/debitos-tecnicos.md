# Débitos técnicos e melhorias

Registro do que foi identificado e **ainda não decidido nem implementado**. Cada item vira issue e, quando aprovado, decisão no `DECISIONS.md`. Itens que contrariam uma regra RN-xx ou uma decisão D0xx dizem qual, porque mudar o item exige revisar a regra antes.

## Direção do produto (registrada em 2026-11-24)

A v1.0 só lê os dados do cartão e não autoriza pagamento (especificação, "Escopo v1.0 — Fora"; README, "Limitações"). A intenção agora é evoluir o SDK para alimentar um backend que **autoriza de fato**, seja próprio, seja de uma plataforma parceira. O JSON de saída deve chegar o mais perto possível do que um autorizador de mercado espera. Enquanto esse backend não existir, as respostas dele são simuladas (mock) e o resto fica pronto.

## Situação atual: o que a v1.0 faz e deixa de fazer em relação à autorização

| Tema | Hoje | Onde está definido |
|---|---|---|
| Autorização financeira e rede | Fora do escopo. O SDK não faz nenhuma chamada de rede | Especificação "Fora", RN-25 |
| Criptograma (9F26) | Lido quando o cartão o devolve, mas nunca exposto. A API informa só `meta.cryptogramPresent` | RN-27, RN-23, README "Segurança" |
| Validação do criptograma | Fora do escopo; quem valida é o emissor | Especificação "Fora" |
| Diálogo EMV | Para no READ RECORD. Não há GENERATE AC | Especificação "Dentro" |
| Dados do terminal no GPO | Fixos no código: 9F1A `0076`, 9F33 `E0F0C8`, 9F35 `22`, 9F40 `6000F0A001`, TTQ `36004000`, TVR zerado, 9F4E "CashTap". 9F37 vem de `SecureRandom` e 9F02 é o valor real | D013 |
| PIN / CVM | Fora do escopo | Especificação "Fora" |
| Autenticação offline (fDDA/CDA) | Não feita | — |
| Certificação | Sem PCI MPoC, sem EMV L2/L3, sem controles antifraude de produção | README "Limitações", especificação "Fora" |
| Proteção do dado | PAN completo trafega em claro do Kotlin para o JS, uma única vez, no resultado de sucesso. Track 2 e criptograma não saem do nativo | `security.md`, RN-22..27 |
| Tags sensíveis | 9F10 (IAD), 9F26, 57, 9F24 (PAR) e outras estão em `EmvTags.SENSITIVE` e nunca aparecem em claro | D016 |
| JSON para o backend (example) | `transactionId`, `amount`, `currency`, `card{brand, panMasked, expiry, sequence}`, `attempts`, tempos e `capturedAt`. Não leva PAN, criptograma nem dados EMV | `example/src/screens/ResultScreen.tsx` |

## Débitos para chegar à autorização real

### DT-01 — Expor os dados de autorização (criptograma e afins)

Origem: Vitor, durante a validação no device (2026-11-24).

Um autorizador não precisa só do 9F26. Ele precisa do criptograma **e dos dados exatos que entraram no cálculo**, senão o emissor não consegue recalculá-lo. Em ISO 8583 esse pacote vai no campo DE 55 (ICC data), em TLV. Conjunto típico:

- Do cartão: `9F26` (criptograma), `9F27` (CID: ARQC, TC ou AAC), `9F10` (IAD), `9F36` (ATC), `82` (AIP), `84` (DF name), `5F34` (sequencial do PAN), `9F6E`/`9F7C` quando existirem.
- Do terminal, como foram enviados ao cartão: `9F02`, `9F03`, `9F1A`, `5F2A`, `95` (TVR), `9A`, `9C`, `9F37`, `9F33`, `9F34` (resultado de CVM), `9F35`, `9F09`.
- Fora do EMV, vindos do integrador ou da credenciadora: identificador do terminal e do estabelecimento, MCC, modo de entrada (`07`, contactless chip), NSU/STAN.

Conflita com RN-23, RN-27, D016 (9F10 e 9F26 estão em `SENSITIVE`) e com o README. Exige nova decisão que substitua essas regras. A recomendação de mercado é sair no formato do DT-05 (cifrado), não em claro no JSON.

### DT-02 — Mastercard sem criptograma (falta o GENERATE AC)

No Mastercard (M/Chip), o ARQC só é gerado pelo comando GENERATE AC, depois do READ RECORD, a partir do CDOL1. O SDK para antes disso, então uma leitura Mastercard nunca traz criptograma. No Visa (qVSDC) ele já vem no GPO.

A fazer: montar o CDOL1 e enviar GENERATE AC pedindo ARQC.

**Confirmado no device** (2026-11-24, captura `ct_mwunhe7j_5_1004`): o Mastercard físico mostrou "criptograma: não". O registro 1 (SFI 1) traz o CDOL1 (`8C`): `9F02 9F03 9F1A 95 5F2A 9A 9C 9F37 9F35 9F45 9F4C 9F34 9F21 9F7C`. Esses são os dados que o GENERATE AC precisa receber.

### DT-03 — Dados de terminal configuráveis e coerentes com a autorização online

Os valores da D013 estão fixos no código. Em produção, eles vêm da credenciadora e da configuração do terminal.

- **TTQ (9F66) `36004000`:** o bit "online cryptogram required" (byte 2, bit 8) está desligado. Para uma autorização online, o normal é ligá-lo; sem ele o cartão pode decidir offline (TC ou AAC).
- **TVR zerado:** diz ao emissor que o terminal não fez nenhuma verificação (gerenciamento de risco, autenticação offline).
- **9F33, 9F35, 9F40 e 9F4E:** precisam refletir o terminal homologado.

### DT-04 — CVM (PIN, CDCVM) e limites

Acima do limite de CVM definido pela bandeira e pela credenciadora, a transação exige verificação do portador: PIN digitado no próprio celular ou CDCVM (Face ID ou digital, no caso de carteiras). Hoje o SDK não lê os limites, não preenche `9F34` e não captura PIN. A captura de PIN em celular tem requisitos próprios no PCI MPoC.

Evidência no device: a CVM list (`8E`) do Mastercard físico é `42 03` (PIN online, se o terminal suportar) seguida de `1F 03` (sem CVM). O terminal precisa declarar em `9F33` o que suporta e registrar o resultado em `9F34`.

### DT-05 — Proteção do dado no caminho até o backend

Hoje o PAN chega em claro ao JS e ao app integrador. O padrão de mercado é cifrar na origem, no nativo (P2PE com chaves DUKPT injetadas pela credenciadora ou HSM), e entregar ao JS só um blob opaco junto com os dados não sensíveis. Assim o app e o JS ficam fora do escopo do PCI DSS para o PAN. Resolve junto o DT-01: o criptograma e o DE 55 também vão no blob.

### DT-06 — Autenticação offline e gerenciamento de risco do terminal

fDDA (Visa) e CDA (Mastercard) exigem as chaves públicas das bandeiras (CAPK) e verificação de certificado. Hoje isso não é feito, e o TVR reflete essa ausência. Avaliar com a credenciadora o que é obrigatório num terminal "online only".

Evidência no device: o Mastercard físico anuncia CDA no AIP (`1980`) e entrega o material de chaves: índice da CAPK `8F = 06`, certificado do emissor `90` (248 bytes) e certificado do cartão `9F46` (176 bytes).

### DT-07 — Tokens de carteira (Apple Pay, Google Pay)

Na validação, o Apple Pay devolveu o **DPAN** (token), não o número do cartão físico. Um backend real precisa tratar token: o criptograma de carteira tem regras próprias, e o PAR (`9F24`, hoje em `SENSITIVE`) liga o token ao cartão para antifraude e conciliação. A resposta deve indicar se o PAN é token.

### DT-08 — Ciclo da transação com o backend (simulado por enquanto)

Faltam: identificador idempotente da transação, timeout e desfazimento (reversal) quando a resposta não chega, ARPC e scripts do emissor (raros no contactless), e um mock do autorizador no example com aprovação e recusa por regra (valor, bandeira, ausência de criptograma).

### DT-09 — Certificação e antifraude

Kernels EMVCo L2 contactless por bandeira (Visa C-3, Mastercard C-2), certificação L3 com bandeira e credenciadora, e PCI MPoC, que pede atestação do dispositivo, detecção de root, ofuscação e monitoramento. Nada disso se resolve só com código; registrar como pré-requisito de produção.

## Achados da validação no device (2026-11-23/24)

### DT-10 — Recusa do cartão aparece como "bandeira não aceita"

Um Visa respondeu `6A81` e um cartão com AIDs Mastercard brasileiros (`A0000000041010D076xx`) respondeu `6985` ao SELECT AID. O SDK devolve `UNSUPPORTED_BRAND`, e o operador lê "Este cartão não é aceito. Tente um cartão Visa ou Mastercard." para um cartão que **é** Visa ou Mastercard. Contraste com o caso correto: o cartão Elo (PPSE com `A0000004946010`, `A0000004941010` e `A00000015230101010`, Elo e Discover) também recebe `UNSUPPORTED_BRAND`, e nesse caso a mensagem está certa (print `docs/apresentacao/prints/09-erro-bandeira-elo.png`). Hoje os dois casos são indistinguíveis para o operador.

Proposta: código e mensagem próprios para "o cartão recusou a aplicação" (cartão bloqueado ou produto restrito). Registrar também na tabela de divergências do `DECISIONS.md`.

### DT-11 — Roteiro de validação desatualizado

O `docs/validacao-device.md` tem pontos que não batem com o app atual:

- A F1 cita `READY`/`DISABLED`; a tela mostra "NFC pronto"/"NFC desligado".
- No 1.3, "Abrir configurações" fica no modal do SDK: é preciso cobrar com o NFC desligado para ver o botão.
- O 1.6 pede ver os eventos no logcat, mas nada registra eventos de status.
- O 2.3 assume READ RECORD, que não existe no Visa qVSDC.
- Falta avisar que carteiras devolvem DPAN e não servem para os ensaios da F8.

### DT-12 — Seleção de aplicação em cartão múltiplo (crédito, débito, benefício)

O Visa físico usado na validação tem três aplicações no PPSE: `A00000000305076620` "VISA BENEFICIOS" (prioridade 1), `A0000000032010` "VISA ELECTRON" (2) e `A0000000031010` "VISA CREDITO" (3). Pela D014, o SDK escolheu **Benefícios**, a de maior prioridade. Numa cobrança real isso pode lançar no vale-benefício uma venda que deveria ser no crédito.

O padrão das maquininhas no Brasil é o operador ou o portador escolher a modalidade ("Crédito, Débito ou Voucher?"), e aplicações de benefício só são aceitas em estabelecimentos com MCC compatível. Proposta: `capture()` recebe a modalidade desejada ou a UI pergunta quando há mais de uma aplicação, e o resultado informa qual aplicação foi usada. Revisa a D014.

Evidência: export do diagnóstico `ct_mwuk4ely_1_77c5` (2026-11-24). No mesmo export, o GPO devolveu CID `9F27 = 80` (ARQC): o cartão pediu autorização online, o que reforça o DT-01.

O Mastercard físico repetiu o padrão: PPSE com `A0000000043060` "Maestro" (prioridade 1, rótulo "Debito") e `A0000000041010` "Mastercard" (2). O SDK escolheu o **débito** (captura `ct_mwunhe7j_5_1004`).

### DT-13 — Ler todos os registros da AFL aumenta o risco de perder o cartão

O SDK lê todos os registros indicados na AFL. No Mastercard foram 5: o PAN e a validade estão no registro 1 e a Track 2 no 6, mas o 5 e o 7 são certificados de 176 e 248 bytes. Na validação, a 1ª tentativa caiu justamente no registro 7. Parar quando os dados obrigatórios estiverem completos encurta o tempo no campo (cerca de 40 ms aqui).

Conflito: a autenticação offline (DT-06) e o GENERATE AC com CDA (DT-02) precisam desses certificados. Decidir junto com esses itens.

### DT-14 — Aviso do sistema "nenhum app compatível com NFC" depois da leitura

Observado pelo Vitor no 2.7 e confirmado no logcat como sistêmico. O SDK desliga o reader mode no estado terminal (INV-1, RN-11) com o cartão ainda encostado. Cerca de 300 ms depois, o Android detecta o cartão de novo pelo despacho normal, não encontra app para ele e mostra o aviso. Em 13 dos 42 desligamentos do reader mode registrados na sessão, o cartão foi detectado de novo entre 250 e 400 ms depois. Isso aconteceu inclusive nas leituras com sucesso: num balcão real, o aviso apareceria em quase toda venda. Ficou gravado no ensaio da demo, sobre o check verde: "Não foi possível encontrar um app que suporta tag NFC" (`docs/apresentacao/prints/10-aviso-android-nfc.png`).

Opções:
1. `NfcAdapter.ignore(tag, debounceMs, …)` (API 24) antes de `disableReaderMode`: o sistema ignora aquela tag até ela sair do campo. Risco: cartões que trocam o UID a cada ativação podem não ser reconhecidos como a mesma tag. Validar no device com Visa e Mastercard.
2. Manter o reader mode ligado, com callback que não faz nada, até o modal fechar e o cartão sair do campo. Contraria a INV-1, que exige reader mode desligado em estado terminal: precisa de nova decisão.

### DT-15 — Ensaios aceitam leitura de bandeira diferente da escolhida

Na validação do 6.10, um Mastercard foi lido no bloco "Visa" e entrou no CSV como `cartao=visa, bandeira=mastercard`, sem nenhum aviso. O `scripts/ensaios-resumo.mjs` agrupa por `cartao`, ou seja, pela bandeira escolhida na tela: a linha contaria como Visa e contaminaria os tempos do Visa (`t_read` 134 ms contra cerca de 0–24 ms) se não fosse descartada à mão. O protocolo prevê o descarte ("cartão errado aproximado"), mas depende de o operador perceber.

Proposta: a tela de Ensaios alertar quando `bandeira ≠ cartao` e oferecer o descarte na hora; o script avisar ou excluir essas linhas quando não houver descarte anotado.

Relacionado: a mesma tela não distingue cartão físico de carteira (DT-07). Leituras via Apple Pay têm assinatura de tempo própria (PPSE em cerca de 15–17 ms contra 26–28 ms do Visa físico, e um READ RECORD), mas nada impede que entrem no bloco.

### DT-16 — Leituras dos ensaios só em memória

As leituras da tela de Ensaios ficam no estado do `App.tsx` (`useState<Trial[]>`). Elas sobrevivem à navegação, o que foi verificado no 6.10. Mas se perdem se o processo morrer ou o JS recarregar, e o HyperOS mata apps em segundo plano com frequência. Uma sessão de 10 leituras não exportada se perde inteira.

Os dados de ensaio não contêm dado de cartão (o CSV não tem PAN), então persisti-los não viola a RN-22. Proposta: persistir em armazenamento local ou exportar automaticamente a cada leitura. Até lá, exportar ao fim de cada bloco, como o protocolo já manda, e não sair do app no meio do bloco.

### DT-17 — O driver NFC do aparelho registra o tráfego do cartão no logcat

Achado na validação (2026-11-24). No Xiaomi 2412DPC0AG, o HAL NFC do fabricante (tag `NxpNciR`, processo do sistema) escreve no logcat, em nível Info, os quadros NCI brutos de cada leitura: o **PAN completo** (`5A`), a **Track 2** (`57`), o nome do portador, o IAD e o criptograma. Isso aconteceu no build debug e no release: havia 19 quadros com PAN no buffer do aparelho às 11:48. Os logs do SDK (tag `CashTap`), o diagnóstico, o export e o CSV continuam sem nenhum dado sensível; o vazamento é da plataforma, fora do controle do SDK.

Consequências:
- A RN-23 ("nenhum log contém PAN") só é garantida para os logs do SDK. Documentar no README, em "Limitações", que alguns aparelhos registram o tráfego NFC no log do sistema.
- Num produto real, aparelho com esse comportamento não deveria ser aceito. O PCI MPoC exige atestação do dispositivo (DT-09), e a cifragem na origem (DT-05) não resolve, porque o quadro é registrado antes de chegar ao app.
- Na validação, as cópias locais do logcat foram higienizadas (linhas `NxpNciR` removidas). Limpar o buffer do aparelho com `adb logcat -c` depois de sessões com cartão real.

## Melhorias de produto

- **M-01 — Ícone de bandeira no example:** o resultado mostra um quadrado com o texto "mastercard". Trocar por um ícone. Usar desenho genérico; o logo oficial é marca registrada e o uso depende das regras de marca da bandeira.
- **M-02 — "Criptograma retornado: Não" em vermelho:** no Mastercard, "não" é o esperado (DT-02), mas o vermelho sugere falha. Usar cor neutra ou explicar ("gerado só na autorização").
- **M-03 — Diagnóstico com várias tentativas:** a lista de comandos mistura as tentativas sem separação e **omite o comando que falhou** (o READ RECORD 7 da 1ª tentativa e o SELECT PPSE da 2ª não aparecem). "Tempo por etapa" mostra só a última tentativa sem dizer isso. Proposta: agrupar por tentativa e listar o comando que falhou com o erro (sem SW).
- **M-05 — Botão "Compartilhar" sobre o JSON:** no resultado, com "JSON para o backend" aberto, o botão cobre o fim da linha `transactionId` (print `docs/apresentacao/prints/06-json-backend.png`). Reservar espaço para o botão ou colocá-lo fora do bloco de código.
- **M-04 — Mostrar a aplicação usada:** o resultado não diz se a leitura foi no débito (Maestro / Visa Electron), no crédito ou no benefício. Ligado ao DT-12.
