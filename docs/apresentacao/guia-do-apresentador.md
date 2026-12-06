# Guia do apresentador: CashTap de ponta a ponta

Leia de cima para baixo uma vez. Na véspera, releia só a seção 1 ("Em 1 minuto"), a seção 12 ("Números para ter na ponta da língua") e o banco de perguntas (seção 11).

Sumário:
1. Em 1 minuto
2. Conceitos que você precisa dominar
3. O ecossistema de pagamento: onde o CashTap entra
4. Arquitetura e por que cada decisão
5. Uma cobrança do toque ao resultado
6. O diálogo EMV com os seus cartões reais
7. Robustez
8. Segurança
9. Como foi validado
10. Resultados e como defendê-los
11. Banco de perguntas e respostas
12. Números para ter na ponta da língua
13. O que dizer quando não souber

---

## 1. Em 1 minuto

> O CashTap é um SDK para apps React Native que transforma um celular Android com NFC em leitor de cartão por aproximação. O app que integra faz uma única chamada, `capture({ amountCents })`. O SDK abre a própria interface, liga o leitor NFC, conversa com o chip do cartão seguindo o padrão EMV, trata cartão afastado, tempo esgotado e cancelamento, e devolve um resultado com bandeira, número (completo e mascarado), validade e métricas. Ele não autoriza o pagamento: entrega os dados para que um backend autorize. No aparelho real, a leitura leva cerca de 0,2 s (mediana de 226 ms na Sessão 1), com 95% de sucesso em 20 tentativas.

As três ideias que sustentam tudo:
1. **Inversão de controle:** quem integra não desenha tela nem conhece protocolo; o SDK conduz o fluxo inteiro.
2. **Núcleo testável sem hardware:** a decisão (máquina de estados) é uma função pura em TypeScript, e o protocolo (EMV) é Kotlin puro, sem Android. Os dois rodam em testes comuns.
3. **Segurança por construção:** mascaramento na origem, lista de permissões no diagnóstico, nenhuma rede e nenhuma persistência.

---

## 2. Conceitos que você precisa dominar

### Rádio e transporte

| Termo | O que é | No CashTap |
|---|---|---|
| **NFC** | Comunicação por campo magnético a poucos centímetros (13,56 MHz). O celular gera o campo e o cartão, sem bateria, é alimentado por ele | O celular é o leitor |
| **ISO 14443 (A/B)** | Norma de cartões por aproximação: como o cartão é detectado e ativado | O reader mode escuta só tipo A e B |
| **ISO-DEP / IsoDep** | A camada de transporte sobre a ISO 14443 que carrega comandos de cartão inteligente | `IsoDep.transceive(bytes)` envia um comando e recebe a resposta |
| **Reader mode** | API do Android (`enableReaderMode`) que dá ao app em primeiro plano o controle exclusivo do leitor NFC | O SDK liga com 4 flags: NFC A, NFC B, sem checagem NDEF, sem som do sistema |
| **NDEF** | Formato de "etiqueta" NFC (URL, texto). Cartão de pagamento não usa | Pular a checagem NDEF economiza tempo |

### Protocolo do cartão

| Termo | O que é |
|---|---|
| **APDU** | A unidade da conversa: um **comando** (do celular) e uma **resposta** (do cartão). O comando tem cabeçalho `CLA INS P1 P2` + dados; a resposta tem dados + **status word** (SW) de 2 bytes |
| **SW `9000`** | "OK". Outros comuns: `6A82` (não encontrado), `6A81` (função não suportada / cartão bloqueado), `6985` (condições de uso não satisfeitas), `6A83` (registro não encontrado) |
| **EMV** | Padrão de pagamento com chip (Europay, Mastercard, Visa), mantido pela EMVCo. Define os comandos e os dados. Por aproximação, cada bandeira tem o seu "kernel" (Visa qVSDC/Kernel 3, Mastercard M/Chip/Kernel 2) |
| **TLV / BER-TLV** | Formato de todos os dados: **T**ag (o que é), **L**ength (tamanho), **V**alue (o valor). Ex.: `5F24 03 321231` = validade 31/12/2032. Tags podem ser aninhadas. O CashTap tem um parser próprio |
| **AID** | Identificador de uma aplicação no chip. Os 5 primeiros bytes (RID) dizem a bandeira: `A000000003` Visa, `A000000004` Mastercard, `A000000494` Elo |
| **PPSE** | "Diretório" de aplicações do cartão por aproximação, nome fixo `2PAY.SYS.DDF01`. É a primeira pergunta |
| **PDOL** | Lista que o cartão manda dizendo quais dados do terminal quer receber no próximo passo (valor, data, país…) |
| **GPO** | *Get Processing Options*: o celular manda os dados pedidos no PDOL e o cartão inicia a transação |
| **AIP / AFL** | Na resposta do GPO: o AIP diz o que o cartão suporta; a AFL diz **quais registros ler** |
| **READ RECORD** | Lê um registro indicado pela AFL |
| **PAN** | O número do cartão (tag `5A`) |
| **Track 2 equivalente** | Tag `57`: PAN + validade + código de serviço + dados do emissor, no formato da tarja magnética |
| **DPAN / token** | Número substituto que carteiras (Apple Pay, Google Pay) usam no lugar do PAN real |

### Criptografia e autorização

| Termo | O que é |
|---|---|
| **Criptograma (ARQC, tag `9F26`)** | Assinatura que o chip calcula com uma chave secreta compartilhada só com o banco emissor, sobre os dados da transação. Prova ao banco que aquele cartão físico estava presente naquela transação |
| **CID (`9F27`)** | Tipo do criptograma: `80` = ARQC (pede autorização online), `40` = TC (aprovado offline), `00` = AAC (recusado) |
| **ATC (`9F36`)** | Contador de transações do cartão. Impede replay |
| **UN (`9F37`)** | Número imprevisível que o terminal manda. Torna cada criptograma único. O CashTap usa `SecureRandom` |
| **GENERATE AC** | Comando que pede o criptograma. No Mastercard é onde ele nasce; o CashTap não envia (fora do escopo) |
| **CDOL1** | Lista de dados que o cartão quer receber no GENERATE AC |
| **CVM** | Verificação do portador (PIN, assinatura, biometria do celular). Fora do escopo |
| **ODA (fDDA / CDA)** | Autenticação offline com certificados de chave pública (o cartão prova que é autêntico sem falar com o banco). Fora do escopo |
| **TVR / TTQ** | TVR: resultado das verificações do terminal. TTQ (`9F66`): o que o terminal Visa suporta |

---

## 3. O ecossistema de pagamento: onde o CashTap entra

```
Portador (cartão) → Terminal (maquininha / CashTap) → Credenciadora (adquirente) → Bandeira → Emissor (banco)
                                                    ←———————— aprovado / recusado ————————
```

- **Emissor:** o banco que emitiu o cartão. Só ele valida o criptograma e decide aprovar.
- **Bandeira:** Visa, Mastercard, Elo. Define as regras e roteia a transação.
- **Credenciadora (adquirente):** Cielo, Stone, Rede… Recebe do terminal e encaminha para a bandeira (mensagem ISO 8583; os dados do chip vão no campo **DE 55**).
- **Terminal:** quem lê o cartão. É o papel que o CashTap cumpre **só até a leitura**.

**O que o CashTap faz:** a parte do terminal que conversa com o cartão e extrai os dados.
**O que não faz:** montar e enviar a mensagem de autorização, falar com credenciadora, validar criptograma, PIN, certificações.

**SoftPOS / Tap to Pay on Android:** é o nome de mercado para "celular como maquininha". Produtos comerciais existem (ex.: oferecidos por credenciadoras), mas são certificados: kernels EMV L2 por bandeira, homologação L3 com a credenciadora e **PCI MPoC** (padrão de segurança para aceitar pagamento em celular comum). O CashTap é a parte de leitura, feita do zero, para estudar e medir; não substitui essas certificações.

---

## 4. Arquitetura e por que cada decisão

```
App integrador ── capture() ──▶ ┌───────────────────────────────┐
                                │ UI (modal)             TS     │  mostra o estado
                                │ Orquestração           TS     │  máquina de estados, timeout, retentativa
                                │ API pública            TS     │  capture, cancel, getNfcStatus…
                                ├──────── Turbo Module ─────────┤  operações atômicas + eventos
                                │ Sessão NFC           Kotlin   │  reader mode, IsoDep, ciclo de vida
                                │ Diálogo EMV + parser Kotlin   │  APDU, TLV, PPSE→AID→GPO→READ (sem android.*)
                                └───────────────────────────────┘
```

| Decisão | Por quê | Alternativa descartada |
|---|---|---|
| **Só Android** (D002) | No Android, `enableReaderMode` + `IsoDep.transceive` dão acesso direto a comandos para qualquer cartão. No iPhone, o Core NFC **bloqueia AIDs de pagamento** para apps de terceiros; o único caminho oficial (Tap to Pay on iPhone) exige permissão da Apple e um PSP parceiro, e o app nunca vê os dados | Core NFC, ProximityReader |
| **Máquina de estados no TypeScript** | É a "política" (timeout, retentativa, mensagens). Como função pura `(estado, evento) → (novo estado, efeitos)`, todas as transições são testáveis com Jest, sem celular | Política no Kotlin: mais difícil de testar e de mudar |
| **Kotlin expõe só operações atômicas** | `startReaderMode`, `readCard`, `cancelRead`… A ponte não guarda memória de fluxo; não há duas fontes de verdade | Kotlin conduzindo o fluxo |
| **Núcleo EMV sem `android.*`** | Depende de interfaces (`Transceiver`, `Clock`, `Logger`). Com um `FakeTransceiver` que responde como um cartão, o diálogo inteiro é testado na JVM | Testar só no aparelho |
| **Sem biblioteca de terceiros para EMV/TLV/NFC** | Requisito do TCC (implementação própria, entendida de ponta a ponta) e menos superfície de dependência | Bibliotecas EMV prontas |
| **Turbo Module + Codegen (Nova Arquitetura, RN 0.88)** | Contrato tipado entre JS e nativo, gerado a partir da spec TS; estruturas complexas atravessam como JSON e são validadas no TS | Bridge antiga |
| **Reader mode, não foreground dispatch** (D012) | O integrador não escreve nada na Activity dele; o SDK controla o rádio e o libera ao sair do app | `enableForegroundDispatch` |
| **Resultado discriminado, `capture()` nunca rejeita por erro esperado** | Quem integra trata um `switch(status)` em vez de `try/catch` com erros misturados | Promise rejeitada a cada falha |

Detalhes técnicos que podem aparecer:
- **Threads:** toda troca de comando com o cartão roda num executor de thread única; nada de I/O na main thread. O callback de tag detectada só guarda a tag e emite um evento.
- **Ciclo de vida:** o reader mode desliga em `onHostPause` e religa em `onHostResume` se a cobrança estiver ativa (validado no 2.7: Home → voltar → leu).
- **Canal com o cartão:** todo `connect()` tem `close()` em `finally`; perda do cartão (`TagLostException`/`IOException`) vira `CARD_REMOVED`, erro recuperável.
- **Tag de uso único:** cada leitura exige uma aproximação; isso torna a retentativa previsível.

---

## 5. Uma cobrança do toque ao resultado

| # | O que você vê | O que acontece por dentro | Estado |
|---|---|---|---|
| 1 | Toca "Cobrar R$ 25,00" | `capture({ amountCents: 2500 })`; parâmetros validados (valor > 0; timeout ajustado para 10–120 s, padrão 30 s; retentativas 0–5, padrão 2) | — |
| 2 | Modal sobe | O SDK consulta se o NFC está ligado | `CHECKING` |
| 3 | "Aproxime o cartão" | Reader mode ligado; o timer de 30 s começa | `WAITING_CARD` |
| 4 | Encosta o cartão, vibração curta | O Android detecta a tag e entrega ao SDK; o TS pede `readCard` | `READING` |
| 5 | "Lendo cartão… não afaste", barra avança | Kotlin abre o IsoDep e faz PPSE → AID → GPO → READ RECORD | `READING` |
| 6 | — | Dados extraídos, PAN mascarado, buffers zerados; resultado volta como JSON e é validado no TS | `PROCESSING` |
| 7 | Check verde, vibração dupla | Reader mode desligado; a promise resolve com `success` | `SUCCESS` |
| 8 | Modal fecha (~1,5 s) | Tela final exibida e encerrada | `IDLE` |

Desvios: cartão afastado → `RECOVERABLE_FAILURE` ("Tentativa 2 de 3") → volta a `WAITING_CARD`; 30 s sem cartão → `TIMEOUT`; cancelar → `CANCELLED`; NFC desligado → `ERROR(NFC_DISABLED)` com "Abrir configurações".

---

## 6. O diálogo EMV com os seus cartões reais

### Visa físico (194 ms, 3 comandos)

1. **SELECT PPSE** (27 ms) → 3 aplicações: `A00000000305076620` "VISA BENEFICIOS" (prioridade 1), `A0000000032010` "VISA ELECTRON" (2), `A0000000031010` "VISA CREDITO" (3).
2. **SELECT AID** "VISA BENEFICIOS" (23 ms) → o cartão manda o PDOL pedindo 9 dados do terminal (33 bytes): TTQ, valor, outro valor, país, TVR, moeda, data, tipo, número imprevisível.
3. **GPO** (75 ms) com valor R$ 10,00, moeda `0986` (BRL), país `0076`, data e UN aleatório → resposta **formato 2** (tag `77`) com **tudo**: Track 2 (`57`, de onde sai o PAN), nome, IAD, **criptograma `9F26`**, **CID `80` (ARQC)**, ATC `0004`.
4. **READ RECORD:** nenhum, porque não veio AFL.

Por que o GPO é lento no Visa: é ali que o chip calcula o criptograma.

### Mastercard físico (228 ms, 8 comandos)

1. **SELECT PPSE** (27 ms) → `A0000000043060` "Maestro" (débito, prioridade 1) e `A0000000041010` "Mastercard" (2).
2. **SELECT AID** "Maestro" (18 ms) → **sem PDOL**.
3. **GPO** vazio (`83 00`, 25 ms) → só AIP (`1980`, suporta CDA) e AFL: registros 1 e 4–7 do arquivo 1.
4. **READ RECORD × 5** (116 ms):
   - Registro 1: PAN, validade `321231`, data de início, e o **CDOL1** (o que o cartão pediria no GENERATE AC).
   - Registro 4: códigos de ação do emissor e a **lista de CVM** (`42 03`: PIN online se o terminal suportar; senão `1F 03`: sem CVM).
   - Registro 5: certificado da chave pública do cartão (176 bytes).
   - Registro 6: Track 2.
   - Registro 7: certificado da chave pública do emissor (248 bytes).
5. Sem criptograma: ele só nasceria no **GENERATE AC**, que o SDK não envia.

### A lição

Mesmo padrão, implementações diferentes: o Visa concentra o trabalho no GPO; o Mastercard, nos registros. Por isso o SDK **segue o que o cartão indica** (PDOL, AFL) em vez de uma sequência fixa.

### Seleção de aplicação

O SDK filtra o PPSE pelos AIDs que conhece (só Visa e Mastercard, RN-13) e escolhe pela **prioridade que o cartão declara** (tag `87`; 1 é a maior). Se o PPSE não existe (`6A82`), tenta os AIDs conhecidos diretamente (RN-15). Se o GPO responde "condições não satisfeitas" (`6984`/`6985`/`6986`), tenta a próxima aplicação.

---

## 7. Robustez

- **Retentativa automática (RN-07/RN-08):** `CARD_REMOVED`, `PROTOCOL_ERROR` e `PARSE_ERROR` são recuperáveis. Com o padrão de 2 retentativas, a 3ª falha encerra com `READ_FAILED_MAX_RETRIES`. A UI mostra "Tentativa 2 de 3".
- **Cartão que volta cedo:** se o cartão é reaproximado durante a tela de falha, ou durante a própria leitura que vai falhar, ele é lido na hora, sem esperar (D017; validado no 2.13 e no 5.4).
- **Timeout:** 30 s por padrão, medido 30,03 s no aparelho. Depois dele o reader mode está desligado: encostar o cartão não faz nada (5.2).
- **Cancelamento por estado:** imediato em "aguardando" e "falha"; **diferido** em "lendo" (espera o comando atual terminar, nunca corta o rádio no meio, e descarta os dados); ignorado em "processando" (a leitura já acabou).
- **NFC desligado pelo operador:** vira erro na hora, em vez de esperar o timeout; ligar de novo reverifica sozinho.
- **Concorrência:** um segundo `capture()` com outro em andamento devolve `ALREADY_RUNNING`; eventos são processados em fila.
- **Caso real para contar:** o Mastercard que levou 3 tentativas: perdeu o cartão no 7º comando (o maior, um certificado de 248 bytes), depois no 1º, e leu na 3ª, sem o app integrador fazer nada.

---

## 8. Segurança

| Regra | O que garante |
|---|---|
| RN-22 | Nada lido do cartão é persistido (disco, cache, preferências) |
| RN-23 | Nenhum log do SDK contém PAN completo, Track 1/2, nome ou criptograma |
| RN-24 | Mascaramento **na origem**: `123456******7890` (6 + 4, o máximo permitido pelo PCI DSS para exibição) |
| RN-25 | Nenhuma chamada de rede no pacote (verificado por grep no QA) |
| RN-26 | Buffers com dado sensível zerados após montar o resultado, "na medida em que a plataforma permite": strings JVM/JS são imutáveis, limitação documentada |
| RN-27 | Criptograma nunca exposto; só "presente: sim/não" |

**Allowlist e não denylist (D016):** no diagnóstico, só aparecem em claro as tags explicitamente liberadas; todo o resto, inclusive tag desconhecida, vira `**`. Motivo concreto: o certificado `9F46` parece inofensivo (é "público"), mas contém o PAN, recuperável com a chave pública da autoridade certificadora, que também é pública. Numa denylist, esquecer uma tag vaza; na allowlist, esquecer uma tag só esconde demais.

**Erros de parsing citam só posições (offsets), nunca bytes:** num parse desalinhado, os "bytes da tag" poderiam ser dígitos do PAN.

**Verificado no aparelho:** export do diagnóstico com `5A`, `57`, `5F20` (nome), `9F26`, `9F10` mascarados; nenhum PAN nos logs `CashTap`, nos exports ou nos CSVs.

**A ressalva (DT-17):** o driver NFC do próprio Xiaomi (`NxpNciR`, componente do sistema) escreve no log do Android o tráfego bruto, com PAN e Track 2. Não é o SDK, e o SDK não consegue impedir. Isso mostra por que o mercado exige **atestação do dispositivo** (PCI MPoC): segurança de pagamento não depende só do app.

**LGPD:** o PAN é dado pessoal. Base legal, finalidade, transmissão e retenção depois que o SDK devolve o resultado são responsabilidade do app integrador (README).

---

## 9. Como foi validado

**Testes automatizados (sem celular):**
- **224 testes Jest** (TypeScript): máquina de estados (todas as transições e invariantes), runner com relógio falso (timeout, retentativa, cancelamento, ALREADY_RUNNING), validação de parâmetros, catálogo de erros, fronteira nativa, UI por estado.
- **133 testes JUnit** (Kotlin, na JVM): hex, APDU, parser TLV (1 e vários bytes de tag, comprimentos `81`/`82`, aninhado, truncado), seleção de aplicação, PDOL, AFL, orquestrador com `FakeTransceiver` (Visa, Mastercard, `6A82`, sem PDOL, cartão removido, bandeira não suportada), extração, mascaramento.
- **Cobertura mínima de 90%** de linhas no núcleo (`src/core`, erros, `emv/`), verificada no CI.
- Nome dos testes referencia a regra (`RN-15: 6A82 no PPSE tenta AID direto`), o que dá rastreabilidade requisito → teste.

**Processo:** cada fase (F1–F8) passou por um agente de QA (roda tudo de novo e mapeia critério de aceite a teste) e um de Tech Lead (revisa o diff contra as regras); merge só com os dois aprovando.

**Validação no aparelho (2026-11-23/24):** roteiro `docs/validacao-device.md`. Validado: F1 (estado do NFC, configurações, ciclo de vida), leitura Visa e Mastercard físicos, diagnóstico, mascaramento, reader mode após Home, cancelamento, timeout, retentativa até o máximo, cartão não suportado, tela de ensaios. Pulado por tempo: NFC desligado durante a cobrança (5.5–5.8), botão Voltar (6.13), acessibilidade e layout (6.8, 6.12, 6.14, 6.17).

---

## 10. Resultados e como defendê-los

**Hipóteses (protocolo dos ensaios):**
- **H1:** taxa de sucesso (sucesso + recuperado) ≥ 95% por bandeira.
- **H2:** mediana de `t_ciclo` (do início da leitura ao resultado) < 1 s.

**Sessão 1 (2026-11-24, release, 10 Visa + 10 Mastercard):**

| | Visa | Mastercard | Total |
|---|---|---|---|
| Sucesso | 10/10 = 100% (8 de primeira, 2 recuperadas) | 9/10 = 90% | 19/20 = 95% |
| IC 95% (Wilson) | 72–100% | 60–98% | 76–99% |
| Mediana `t_ciclo` | 196 ms | 231 ms | 226 ms |
| p90 `t_ciclo` | 249 ms | 284 ms | 266 ms |
| Etapa dominante | GPO 94 ms | READ 123 ms | |
| Overhead | ~56 ms | ~60 ms | ~58 ms |

**Como defender:**
- **H2 está confirmada com folga:** até o p90 fica abaixo de 0,3 s.
- **H1 é preliminar:** com n = 10, uma falha derruba 10 pontos e o intervalo de confiança é largo. O protocolo prevê 60 leituras em 3 sessões, em dias diferentes, com a ordem das bandeiras alternada (para não confundir bandeira com aquecimento, bateria ou cansaço).
- **A falha:** o cartão entrou e saiu do campo 3 vezes em 2,7 s, duas antes de qualquer resposta; ele já havia sido detectado pelo sistema antes do início da tentativa. Sinal de posicionamento (a sessão foi feita sem marcar a antena). Foi contada como falha, porque descartar exigiria certeza do erro de procedimento: escolha conservadora.
- **Por que Wilson:** com n pequeno e taxa perto de 100%, o intervalo "normal" (Wald) dá limites absurdos (acima de 100% ou com largura zero); Wilson se comporta bem nesses extremos.
- **Overhead:** `t_ciclo` − soma das etapas = custo da ponte nativa, da extração e da máquina de estados. ~58 ms, consistente entre bandeiras.
- **`t_deteccao` e `t_total` não entram na comparação:** dependem da reação do operador.

**Ameaças à validade (diga antes que perguntem):** um cartão por bandeira (comparar bandeiras é comparar dois cartões); um único aparelho; os cartões leram débito/benefício e não crédito (prioridade do cartão); sessão sem marca na antena; o log de depuração do SDK estava ligado (impacto desprezível); o bloco Mastercard ficou rotulado "sessão 2" por engano, documentado sem editar o dado bruto.

---

## 11. Banco de perguntas e respostas

### Macro

**"Isso substitui uma maquininha?"**
Ainda não. Ele cobre a leitura, que é a parte técnica mais específica. Para cobrar de verdade faltam a autorização com a credenciadora, a verificação do portador (PIN) acima do limite e as certificações EMV e PCI MPoC. O SDK foi desenhado para ser essa camada de leitura de um produto assim.

**"Qual a diferença para o Tap to Pay que bancos e credenciadoras já oferecem?"**
Aqueles produtos são certificados e fechados: o app recebe só o resultado. O CashTap implementa a leitura do zero, de forma aberta, para estudar, medir e documentar o processo, e expõe uma API simples para apps React Native.

**"Por que não iOS?"**
Restrição da plataforma, não técnica: o iPhone bloqueia a leitura de cartões de pagamento por apps de terceiros; o caminho oficial (Tap to Pay on iPhone) exige aprovação da Apple e parceria com um PSP, e mesmo assim o app nunca vê os dados. O núcleo EMV seria reaproveitável se a Apple abrisse esse acesso.

**"Quem usaria?"**
Um app de pequeno comércio, de entregas, de eventos: qualquer app React Native que precise capturar um cartão sem hardware extra, desde que integre um backend autorizador.

**"Qual o maior risco de levar isso para produção?"**
Segurança e certificação: o dado do cartão passa por um celular comum, que o lojista não controla (o próprio driver do Xiaomi registra o tráfego). O padrão de mercado resolve com atestação do aparelho e cifragem do dado na origem (P2PE).

**"O que foi mais difícil?"**
Boas respostas: (1) o comprimento exato de cada dado no PDOL, em que um byte errado faz o cartão recusar sem explicação; (2) a máquina de estados com cancelamento e cartão que volta no meio da leitura; (3) o que só o hardware mostrou: cartão múltiplo, aviso do Android, driver registrando o tráfego.

### Técnicas: protocolo

**"Como o SDK sabe a bandeira?"**
Pelo RID do AID (5 primeiros bytes), nunca pelo número do cartão (RN-20). `A000000003` = Visa, `A000000004` = Mastercard.

**"Por que o Visa não teve READ RECORD?"**
Perfil qVSDC: a resposta do GPO já traz Track 2, PAN e criptograma, e não traz AFL. Sem lista de registros, não há o que ler.

**"Por que o Mastercard não gera criptograma?"**
No M/Chip o criptograma sai do comando GENERATE AC, depois da leitura dos registros, a partir do CDOL1. O SDK para antes, porque o escopo é leitura, não transação. É o item DT-02 dos próximos passos.

**"O criptograma do Visa serviria para autorizar?"**
É um ARQC real (CID `80`), mas sozinho não basta: o emissor precisa dos dados exatos que entraram no cálculo (valor, data, UN, ATC, TVR, IAD…), que vão juntos no DE 55. E os dados de terminal do SDK são fixos no código, não de um terminal homologado. Está mapeado como DT-01/DT-03.

**"O que é o PDOL e por que é perigoso?"**
É a lista de dados que o cartão quer receber no GPO, cada um com comprimento exato. O SDK monta a resposta seguindo as regras do EMV Book 3 (numérico completa à esquerda; o resto, à direita). Um erro de comprimento e o cartão recusa sem dizer por quê.

**"E se o cartão não tiver PPSE?"**
Se o SELECT PPSE responde `6A82`, o SDK tenta selecionar diretamente os AIDs conhecidos de Visa e Mastercard (RN-15).

**"Por que o Visa escolheu 'Benefícios' e não crédito?"**
O cartão declara a prioridade de cada aplicação (tag `87`), e o SDK respeita a maior. É o comportamento de terminal sem seleção pelo portador. Maquininhas no Brasil perguntam "crédito ou débito?"; o SDK ainda não pergunta (DT-12).

**"O que significam `6A81` e `6985` que apareceram?"**
Respostas do cartão recusando a aplicação: `6A81` (função não suportada, típico de cartão bloqueado) num Visa e `6985` (condições não satisfeitas) num cartão de benefício Mastercard. O SDK hoje mostra "cartão não aceito", a mesma mensagem do Elo, que não é suportado. Separar os dois casos está nos próximos passos (DT-10).

**"Apple Pay funciona?"**
Funciona: o iPhone se comporta como um cartão. Mas ele entrega o **token** (DPAN), não o número do cartão físico; o backend precisa tratar isso. Não entrou nos ensaios.

### Técnicas: implementação

**"Por que a máquina de estados no TS e não no Kotlin?"**
Para ser uma função pura e testável com Jest e relógio falso, e para que o Kotlin fique fino e sem política. Todas as transições e invariantes têm teste; o Kotlin só executa operações atômicas.

**"Como vocês testam EMV sem cartão?"**
O núcleo depende de uma interface `Transceiver`. Nos testes, um `FakeTransceiver` responde com vetores de cartões de teste (PANs públicos de teste) e simula cartão removido, `6A82`, sem PDOL etc.

**"O que acontece se o app for para segundo plano no meio?"**
O reader mode desliga em `onHostPause` e religa ao voltar, se a cobrança continuar ativa. Validado no aparelho.

**"Por que 30 s de timeout e 2 retentativas?"**
São os padrões da especificação; o integrador pode ajustar (timeout de 10 a 120 s; retentativas de 0 a 5). Valores fora da faixa são ajustados ao limite, não rejeitados.

**"O que é o overhead de ~58 ms?"**
Tempo fora do diálogo com o cartão: abrir o canal IsoDep, atravessar a ponte nativa até o JS e voltar, extrair e mascarar, e a máquina de estados. Consistente entre bandeiras, o que indica custo fixo da arquitetura.

**"Por que o resultado atravessa a ponte como JSON?"**
O Codegen trafega tipos simples; estruturas complexas vão como string JSON e são validadas campo a campo no TS (formato inválido vira `PARSE_ERROR`, nunca um cast cego).

### Técnicas: segurança

**"O PAN completo aparece em algum lugar?"**
Uma única vez, no objeto de resultado de sucesso, sempre junto do mascarado, porque o app integrador precisa dele para enviar ao backend. Nunca em log, diagnóstico, export ou tela.

**"Vocês zeram a memória?"**
Os buffers de bytes, sim, após montar o resultado. Strings em JVM e JS são imutáveis e não dá para zerar; está documentado como limitação (RN-26).

**"Isso é compatível com PCI DSS?"**
O mascaramento segue o PCI DSS (no máximo 6 primeiros e 4 últimos). Mas o SDK não é certificado, e o app que recebe o PAN em claro entra no escopo do PCI DSS. Em produção, o caminho é cifrar na origem (P2PE/DUKPT) e o app só ver um blob cifrado (DT-05).

**"E o driver que registra o cartão?"**
Achado da validação: no Xiaomi testado, o componente NFC do sistema escreve o tráfego bruto no log. Ler esse log exige depuração USB ou permissão de sistema, mas é um vazamento da plataforma. Justifica a exigência de atestação de dispositivo do PCI MPoC.

### Sobre os resultados

**"10 leituras por bandeira é pouco."**
Concordo, por isso está marcado como preliminar. O protocolo prevê 30 por bandeira em 3 sessões; mesmo com 30 de 30, o intervalo de confiança vai de cerca de 88,6% a 100%. O resultado é apresentado como estimativa com incerteza, não como teste de significância.

**"Por que o Mastercard é mais lento se o Visa faz criptografia?"**
Porque o Mastercard faz 8 trocas com o cartão contra 3 do Visa; cada ida e volta pelo rádio custa ~15–40 ms. O custo de rádio dos registros supera o custo da criptografia no GPO do Visa.

**"Como garantem que o tempo medido é real?"**
Os tempos vêm de um relógio monotônico, por etapa, no Kotlin, e batem com o log do sistema (ex.: PPSE 26,6 ms no diagnóstico e no logcat). O mascaramento do diagnóstico acontece fora do cronômetro das etapas.

---

## 12. Números para ter na ponta da língua

| | |
|---|---|
| Leitura (mediana, Sessão 1) | **226 ms** (Visa 196 · Mastercard 231) |
| Limite da hipótese | 1 s |
| Sucesso | **19/20 = 95%** (Visa 100% · Mastercard 90%) |
| Comandos por leitura | Visa 3 · Mastercard 8 |
| Etapa mais pesada | Visa: GPO ~94 ms · Mastercard: registros ~123 ms |
| Overhead da arquitetura | ~58 ms |
| Timeout padrão | 30 s (medido: 30,03 s) |
| Retentativas padrão | 2 (3 tentativas no total) |
| Testes | 224 Jest + 133 JUnit; cobertura do núcleo ≥ 90% |
| Mascaramento | 6 primeiros + 4 últimos |
| Aparelho | Xiaomi 2412DPC0AG, Android 15 |
| Débitos mapeados para produção | 17 (DT-01 a DT-17) |

---

## 13. O que dizer quando não souber

- "Essa parte está fora do escopo do trabalho, que vai até a leitura. Está mapeada nos próximos passos como [item]."
- "Não medi isso. O que eu medi foi [número], e o protocolo das próximas sessões cobre [o restante]."
- "Boa pergunta; o comportamento depende do cartão. O que vi nos meus cartões foi [Visa X, Mastercard Y]."

Nunca afirme que o SDK autoriza pagamento, que é certificado, que funciona no iPhone ou que foi testado com muitos cartões ou aparelhos.
